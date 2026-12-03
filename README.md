# 🛡️ Zero-Trust Self-Hosted Nextcloud on AWS EC2 over WireGuard

A hardened, private cloud storage deployment hosted on AWS EC2 (`eu-north-1`) and accessible **exclusively** via an encrypted WireGuard VPN overlay (`10.8.0.0/24`). Public HTTP/HTTPS ports (`80/443`) are completely closed at both the AWS Security Group and host firewall levels, eliminating public web attack surfaces.

![Network & Cloud Architecture](assets/architecture.png)

---

## 🏗️ Network & Security Architecture

| Layer | Technology / Component | Addressing / Port | Security & Design Rationale |
| :--- | :--- | :--- | :--- |
| **Cloud Edge** | AWS Security Group (`eu-north-1`) | Inbound: `UDP 51820`, `TCP 22` | Public ports `80` and `443` are blocked (`0.0.0.0/0` denied); Nextcloud is invisible to public internet scanners. |
| **Overlay VPN** | WireGuard (`wg0`) | `10.8.0.0/24` (`.1` Server, `.2` Laptop, `.3` Mobile) | ChaCha20-Poly1305 encrypted tunnel over `UDP 51820` underlay. |
| **Host Hardening** | `UFW` + `Fail2Ban` + Key-Only SSH | `allow in on wg0 to any port 80` | Default-deny inbound policy; SSH restricted to Ed25519 keys with brute-force protection. |
| **Web / Reverse Proxy** | Nginx | Bound strictly to `10.8.0.1:80` | Rejects connections on public/eth0 interfaces; blocks direct access to `/config` and `/data`. |
| **Application Runtime** | PHP 8.5-FPM | Unix Socket (`/run/php/php8.5-fpm.sock`) | Local socket communication skips TCP overhead; `512M` memory/upload ceiling tuned for file sync. |
| **Database & Storage** | MariaDB + 20 GB EBS (`gp3`) | `127.0.0.1:3306` + `2 GB Swapfile` | Database bound strictly to loopback; `2 GB` swap (`vm.swappiness=10`) prevents OOM kills on 1 GB RAM. |

---

## ⚙️ Resource Optimization on `t3.micro` (1 GB RAM)

Running a full LEMP + Nextcloud stack on an AWS Free Tier `t3.micro` instance requires careful storage and memory engineering:

1. **Live EBS Volume Expansion:** Expanded root EBS volume from `8 GB` to `20 GB` (`gp3`) and extended the partition and `ext4` filesystem online using `growpart /dev/nvme0n1 1` and `resize2fs /dev/nvme0n1p1`.
2. **OOM Protection via Swapfile:** Provisioned a `2 GB` swapfile (`/swapfile`, mode `600`) with `vm.swappiness=10` so Ubuntu prioritizes physical RAM for active requests while absorbing PHP-FPM/MariaDB memory spikes during file uploads.
3. **Loopback & Interface Isolation:**
   * **Nginx** binds only to `10.8.0.1:80` (WireGuard interface).
   * **MariaDB** accepts connections only from `'nextclouduser'@'localhost'`.

---

## 📂 Repository Structure

```text
├── assets/
│   └── architecture.png          # Dark-theme topology & traffic flow diagram
├── configs/
│   ├── nginx-nextcloud.conf      # Sanitized Nginx reverse proxy & FastCGI config
│   └── wg0-server.conf.example   # WireGuard gateway peer configuration template
└── README.md                     # Architecture overview & deployment documentation
```

---

## 🔍 Verification & Hardening Checks

```bash
# Confirm Nginx listens ONLY on the WireGuard IP (10.8.0.1) and NOT 0.0.0.0
sudo ss -tlnp | grep nginx

# Verify UFW restricts HTTP traffic strictly to the wg0 interface
sudo ufw status verbose

# Verify 20 GB disk expansion and 2 GB swap availability
df -h / && free -h
```
