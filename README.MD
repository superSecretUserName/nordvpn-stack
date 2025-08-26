# VPN Stack (Raspberry Pi 5) — Gluetun (NordVPN via WireGuard **private key**)

Minimal setup to run a **VPN gateway container** (Gluetun) on a Pi 5. Any container you want tunneled will **share Gluetun’s network stack**, while the host (and your **Tailscale exit node**) stays untouched.

> Compose is kept intentionally small: Gluetun is configured for **NordVPN + WireGuard** and reads your **private key** from `.env`. :contentReference[oaicite:0]{index=0}

---

## Files

- **`.env.template`** → copy to `.env` and fill in your values.
- **`docker-compose.yml`** → runs `qmcgaw/gluetun` with:
  - `VPN_SERVICE_PROVIDER=nordvpn`
  - `VPN_TYPE=wireguard`
  - `WIREGUARD_PRIVATE_KEY=${WIREGUARD_PRIVATE_KEY}`
  - `SERVER_COUNTRIES=${SERVER_COUNTRIES}`  
  (See compose for exact envs.) :contentReference[oaicite:1]{index=1}

---

## Quick start

1. **Install Docker (if needed)**
   ```bash
   curl -fsSL https://get.docker.com | sudo sh
   sudo usermod -aG docker "$USER"
   newgrp docker
   ```

2. **Configure environment**
   ```bash
   cp .env.template .env
   nano .env
   ```
   Set:
   - `WIREGUARD_PRIVATE_KEY=` your Nord **WireGuard private key**
   - `SERVER_COUNTRIES=` e.g. `United States` (or leave blank to auto-pick)

3. **Launch**
   ```bash
   docker compose up -d
   docker compose logs -f gluetun
   # wait for "healthy"
   ```

4. **Verify egress (quick one-off)**
   ```bash
   docker compose run --rm --network=service:gluetun busybox wget -qO- https://api.ipify.org; echo
   # Compare with host (should differ):
   curl -s https://api.ipify.org; echo
   ```

---

## Put an app behind the VPN

For any app you want tunneled:

- Add the service with `network_mode: "service:gluetun"`
- Publish its inbound ports **on Gluetun**, not on the app

Example (`qbittorrent` UI on `8080`):
```yaml
services:
  gluetun:
    # ...
    ports:
      - "8080:8080/tcp"   # publish the app's web UI *here* on gluetun

  qbittorrent:
    image: linuxserver/qbittorrent:latest
    depends_on:
      gluetun:
        condition: service_healthy
    network_mode: "service:gluetun"
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=America/New_York
      - WEBUI_PORT=8080
    volumes:
      - ./qbittorrent:/config
      - /path/to/downloads:/downloads
```
Apply:
```bash
docker compose up -d
```
Open: `http://<pi-lan-ip>:8080/`.

---

## Common commands

```bash
# Follow VPN logs
docker compose logs -f gluetun

# Shell inside Gluetun (Alpine)
docker compose exec gluetun sh

# Update images
docker compose pull && docker compose up -d

# Restart only Gluetun
docker compose restart gluetun
```

---

## Troubleshooting (private key mode)

- **Unhealthy / never “healthy”**
  - Double-check `.env` values, especially `WIREGUARD_PRIVATE_KEY`.
  - Try a broader `SERVER_COUNTRIES` or leave it blank.
  - If you see handshake retries, add in compose env: `WIREGUARD_MTU=1380` (or `1320`).

- **App UI not reachable**
  - Ensure the port is published **under `gluetun: ports:`** and the app listens on that port.

- **Need LAN/Tailscale access from VPN’d apps**
  - Add to Gluetun env (compose):  
    `FIREWALL_OUTBOUND_SUBNETS=192.168.0.0/16,10.0.0.0/8,172.16.0.0/12,100.64.0.0/10`

---

## Notes

- Host routing is untouched; your **Tailscale exit node** keeps working as before.
- WireGuard on Pi 5 generally outperforms OpenVPN.
- Keep secrets out of git: commit `.env.template`, **not** `.env` (add `.env` to `.gitignore`).

---

