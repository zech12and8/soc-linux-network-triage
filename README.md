# soc-linux-network-triage
🛡️ Production-ready SOC remote repair &amp; Cisco network triage toolkit. Linux endpoint diagnostics, baseline drift, SIEM JSON export, and safe ACL management.

# 🛡️ SOC Remote Triage & Repair Toolkit

<p align="center">
  <img src="https://img.shields.io/badge/SOC-Toolkit-00ffcc?style=for-the-badge&logo=shield&logoColor=black" alt="SOC Toolkit"/>
  <img src="https://img.shields.io/badge/Platform-Linux%20%7C%20Cisco-blue?style=for-the-badge&logo=linux&logoColor=white" alt="Platform"/>
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License"/>
</p>

> **Production-Grade Bash Scripts for Incident Response, Network Hardening, and Endpoint Triage.**  
> Built for SOC Analysts who need fast, safe, and auditable diagnostics over SSH.

---

## 📖 Overview

This toolkit provides two lightweight, zero-dependency Bash scripts designed for day-to-day SOC operations:
1. **`remote-fix1.sh` (v6)** — Linux Remote Repair & Triage Tool.
2. **`cisco-triageReal1.sh` (v2.0)** — Cisco Network Device Triage & Safe ACL Manager.

Both scripts are **read-only by default** (dry-run safe), log every session for audit trails, and include **self-protection guardrails** to prevent accidental lockouts.

---

## 🐧 1. Linux Remote Repair Tool (`remote-fix1.sh`)

A Linux-only remote triage and repair tool for SOC analysts managing endpoints over SSH.

### ✨ Features
*   🖥️ **Auto-Distro Detection**: Identifies `debian`, `rhel`, `arch`, `alpine`, and `suse` families for package hints.
*   🧠 **One-Shot Triage**: Collects disk usage, uptime, memory, `smartctl` disk health, top processes, active connections, auth logs, and hardware drivers in one report.
*   🌐 **Network & Driver Check**: Uses `lspci`, `lsmod`, and `ethtool` to inspect NIC drivers.
*   🖨️ **Printer Diagnostics**: Detects CUPS printers, checks driverless IPP status, finds error states, and sends test pages.
*   🛡️ **Safe Remediation**: Block attacker IPs (`ufw`/`iptables`), restart services, clean old temp files, or pull logs—with confirmation prompts.
*   ⚡ **Dry-Run Mode**: Pass `--dry-run` to simulate commands without executing them.
*   📝 **Session Logging**: Every action is timestamped and saved to `~/.soc-remote/`.

### 🚀 Usage
```bash
chmod +x remote-fix1.sh
./remote-fix1.sh
