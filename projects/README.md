# Selected engineering case studies

[Back to profile](../README.md)

These public summaries describe academic labs and engineering work. They deliberately omit credentials, personal records, private source code, and employer-specific data.

## 01 — DARKOR Windows Server infrastructure

**Context:** Enterprise-style system administration lab using Windows Server 2019.

**Implemented in the lab:** Active Directory domain, organizational units, user and group administration, DNS/DHCP, GPOs, SMB/NTFS permissions and controlled RDP access.

```mermaid
flowchart LR
  C[Domain client] --> DC[Domain controller]
  DC --> DNS[DNS / DHCP]
  DC --> GPO[Group policies]
  C --> SMB[Shared resources]
  SMB --> ACL[NTFS permissions]
```

**Security concepts:** identity and access management, least privilege, centralized policy and resource permissions.

## 02 — Secure Linux submission and archive platform

**Context:** Five-VM Ubuntu Server lab for student submissions and lifecycle management.

```mermaid
flowchart LR
  T[Test workstation] --> G[Campus gateway]
  G --> D[SFTP deposit]
  G --> P[Apache portal and DNS]
  D --> A[Archive server]
  A -->|Restore and compare SHA-256| D
```

**Implemented:** confined SFTP access, per-user quotas, routed/filtered networks, DNS, scheduled closure of submissions, archive restoration and SHA-256 integrity checks.

**Example validation:** a completed ZIP is processed while a temporary partial submission is excluded; access to restricted reporting is denied from an unauthorized client. See private project report for recorded lab evidence.

## 03 — Defensive IoT security lab

**Context:** ESP32 with Ubuntu and Kali Linux in an authorized isolated environment.

**Tools:** Cowrie SSH honeypot, Snort/Suricata IDS and Wireshark.

**Focus:** observing network traffic, examining access attempts and correlating events with detection signals. The lab demonstrates defensive security concepts; it is not a production monitoring system.

## 04 — Secure industrial IoT maintenance system

**Status:** planned extension of a completed Arduino maintenance-call prototype.

```mermaid
flowchart LR
  S[Sensor and call controls] --> E[ESP32 device]
  E -->|Proposed TLS transport| API[Authenticated gateway]
  API --> DB[(Event history)]
  API --> UI[Dashboard]
  API --> LOG[Audit logs]
```

**Planned controls:** device identity, secure transport, least-privileged dashboard access, network isolation, input validation, rate limiting and security logging. These are design goals, not completed implementation claims.

**Acceptance targets:** verified device authentication, rejection of invalid events, authorization checks, duplicate-event handling and repeatable tests.

## 05 — Enterprise network lab

**Implemented concepts:** VLAN segmentation, IEEE 802.1Q trunks, inter-VLAN routing, STP and connectivity diagnostics with Cisco Packet Tracer.

**Security focus:** distinguishing logical segmentation from access control; verifying intended cross-network connectivity and understanding the limits of simulated environments.

## Other project experience

| Project | Focus |
|---|---|
| Industrial maintenance workflow | Flask, MySQL, application permissions, approvals and auditability |
| Arduino maintenance-call terminal | Ultrasonic sensor, IR controls, state machine and Python dashboard |
| FPGA temperature monitor | VHDL, threshold comparison, ModelSim and local dashboard |
| Linux administration | Quotas, permissions, Bash, services and scheduled tasks |
| Oracle administration | Oracle Linux, database connectivity, SQL and PL/SQL |

All experiments are performed in authorized laboratory environments.
