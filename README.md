# TAHIR-SAIN

Defensive IT diagnostics, public-information checks, metadata inspection, network intelligence, and security education toolkit.

**Version:** 0.1.0  
**Primary platform:** Kali Linux  
**Interface:** Typer + Rich CLI

This project is for authorized defensive learning. It does not invent geolocation, MAC addresses, or account existence, and it does not attack third-party authentication systems.

## Features

1. **Doctor** — Python, package, external tool, API config, and connectivity checks  
2. **IP Geo** — IP classification, optional public providers, RDAP, DNS, authorized private-LAN discovery  
3. **Reverse Image** — SHA-256, aHash, pHash, comparison, manual reverse-search links  
4. **EXIF Inspector** — read-only image metadata and GPS map links when present  
5. **Footprint** — public username/profile checks with evidence-aware statuses  
6. **IoT Exposure** — authorized Shodan/Censys host lookup  
7. **Auth Simulator** — synthetic auth against a local/private lab only  
8. **Device Audit** — read-only local hardening checks  
9. **Wordlist** — synthetic usernames/passwords for lab use  
10. **Credential Audit** — offline hash and weak-password analysis  

## Installation (Kali Linux)

```bash
sudo apt update
sudo apt install -y python3 python3-venv python3-pip
cd TAHIR-SAIN
python3 -m venv .venv
source .venv/bin/activate
pip install -U pip
pip install -e ".[dev]"
```

Optional tools used by some modules:

```bash
sudo apt install -y whois nmap bind9-dnsutils iproute2 network-manager avahi-utils ufw
```

Optional MaxMind support:

```bash
pip install -e ".[geoip]"
# then set MAXMIND_DB=/path/to/GeoLite2-City.mmdb
```

## Windows note

The toolkit runs on Windows for development and unit tests. Device Audit and some IP Geo local commands are Linux-first.

## API configuration

Copy `.env.example` to `.env` and fill only the providers you are allowed to use:

```bash
cp .env.example .env
```

| Variable | Module | Purpose |
| --- | --- | --- |
| `IPINFO_TOKEN` | IP Geo | Approximate public IP geolocation |
| `MAXMIND_DB` | IP Geo | Local MaxMind City database path |
| `SHODAN_API_KEY` | IoT Exposure | Authorized host lookup |
| `CENSYS_API_ID` / `CENSYS_API_SECRET` | IoT Exposure | Authorized host lookup |
| `TAHIR_SAIN_TIMEOUT` | all network modules | Request timeout seconds |
| `TAHIR_SAIN_LOG_LEVEL` | logging | DEBUG/INFO/WARNING/ERROR |

Never commit `.env`. Reports and logs redact configured secrets.

If a key is missing, that integration is reported as **API KEY REQUIRED** / **BLOCKED**, not faked.

## Usage

Interactive menu (default):

```bash
tahir-sain
# or
python -m tahir_sain
```

Direct commands:

```bash
tahir-sain doctor --no-network
tahir-sain ip-geo 8.8.8.8
tahir-sain ip-geo --local
tahir-sain ip-geo --discover 192.168.1.0/28 --authorized
tahir-sain reverse-image data/sample/example.png --compare data/sample/example_similar.png
tahir-sain exif data/sample/example.png
tahir-sain footprint octocat --email user@example.com
tahir-sain iot-exposure 1.1.1.1 --authorized
tahir-sain auth-sim http://127.0.0.1:8765/
tahir-sain device-audit
tahir-sain wordlist usernames ./data/sample/users.txt --limit 20 --overwrite
tahir-sain credential-audit data/sample/credentials.csv --export reports/creds.json --overwrite
```

### Report exports

Most commands accept:

```bash
--export path.json --format json
--export path.md --format md
--export path.csv --format csv
--overwrite
```

Every report includes tool name, version, timestamp, target, scope, findings, evidence, limitations, errors/warnings, and duration. Secrets are stripped.

## Module notes

### Doctor
Distinguishes required packages from optional tools. Never claims a missing binary is installed.

### IP Geo
Private/loopback/link-local/reserved addresses are classified locally and are **not** sent to geolocation providers. Public coordinates are approximate. Public IPs do not reveal remote MACs. LAN discovery requires `--authorized` and a private CIDR.

### Reverse Image
Search links are for manual use. The tool does not claim an image was found online.

### EXIF Inspector
Read-only. Missing fields are reported as unavailable. Metadata may be forged.

### Footprint
Statuses: FOUND, POSSIBLE MATCH, NOT FOUND, PRIVATE, UNAVAILABLE, RATE LIMITED, ACCESS BLOCKED, API KEY REQUIRED, NETWORK ERROR, NOT CHECKED.  
HTTP 403 is ACCESS BLOCKED, not “no account”. No login/password-reset enumeration.

### IoT Exposure
Requires `--authorized`. Provider data is historical, not live reachability.

### Auth Simulator
Loopback by default. Private lab hosts need `--authorized`. Public auth endpoints are rejected. Passwords are masked.

### Device Audit
Read-only. Unavailable ≠ failed.

### Wordlist
Synthetic test data only. Refuses silent overwrites.

### Credential Audit
Offline only. A hash is marked cracked only when a local approved test password matches.

## Testing

```bash
source .venv/bin/activate
python -m pytest -v
ruff check src tests
```

Unit tests mock external APIs and do not need the public internet.

## Security policy

See [docs/authorization.md](docs/authorization.md).

## Known limitations

- Windows lacks many Linux network utilities used by IP Geo local mode and Device Audit.
- Keybase is no longer a reliable public directory.
- Medium public pages often cannot be confirmed as profiles from HTML alone.
- bcrypt/argon2 are detected but not offline-guessed in this version.
- MaxMind requires a local DB file and the optional `geoip` extra.

## License

MIT — see `LICENSE`.
