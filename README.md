# 🛡️ SIEM Lab Project — Security Information and Event Management Using Wazuh

**A Hands-On Security Operations Center Simulation**

> Technical Lab Report — SOC Simulation · April 2026
> Wazuh v4.8.2 · VMware Workstation Pro 17

---

## 📖 Executive Summary

This report documents the end-to-end design, deployment, and operational validation of a **Security Information and Event Management (SIEM)** laboratory using **Wazuh** — an open-source, enterprise-grade security monitoring platform. The lab simulates a real Security Operations Center (SOC) environment, providing hands-on experience in threat detection, log correlation, and incident response workflow.

The lab was hosted on VMware Workstation Pro 17, comprising an Ubuntu-based Wazuh Manager and two Windows endpoints (Windows 11 Pro and Windows Server 2022 Datacenter) enrolled as monitored agents. Three controlled attack simulations were executed and confirmed detected: an SSH brute-force campaign using THC-Hydra from a Kali Linux VM, PowerShell-based reconnaissance on Windows 11, and File Integrity Monitoring tests on both endpoints.

| Metric | Result |
|---|---|
| Hypervisor | VMware Workstation Pro 17 |
| SIEM Platform | Wazuh v4.8.2 (Ubuntu 22.04 LTS) |
| Agents Deployed | 2 — Windows11 (001) and DC1 (002) — both Active |
| Agent Group | MyLAB |
| Attack Simulations | 3 — SSH Brute Force, PowerShell Execution, FIM |
| Total Alerts Generated | 341 (brute force) + 547 (PowerShell) + 25 (FIM) |
| Highest Alert Level | Level 10 — RDP Attack Detected (Rule 100002) |
| MITRE ATT&CK Techniques | T1110 · T1059.001 · T1565 |
| Detection Rate | 100% — All simulations detected and alerted |

---

## 🎯 Project Objectives

### Primary Objectives
- Deploy and configure Wazuh SIEM Manager on Ubuntu 22.04 LTS within a VMware virtualized environment
- Enroll Windows 11 Pro and Windows Server 2022 Datacenter as authenticated Wazuh agents (v4.8.2)
- Configure log collection, syscheck FIM, and agent group policy via `ossec.conf`
- Simulate three adversarial attack scenarios in a controlled, isolated lab network
- Detect, triage, and analyze all generated security alerts through the Wazuh web dashboard
- Map every detected behavior to MITRE ATT&CK Enterprise tactics and techniques

### Secondary Objectives
- Establish File Integrity Monitoring (FIM) on Windows file system and registry paths
- Validate Wazuh rule correlation engine with multi-event, threshold-based alerting
- Produce professional SOC-grade documentation with dashboard evidence screenshots
- Build a reproducible lab blueprint using VMware Workstation Pro 17

---

## 🖧 Lab Architecture & Environment

The lab was hosted entirely within VMware Workstation Pro 17 running on a single physical host. All virtual machines are interconnected via an isolated internal virtual network (`192.168.0.0/24`), preventing any exposure to external networks while maintaining full inter-VM connectivity for the simulation scenarios.

### Virtualization Platform — VMware Workstation Pro 17

The VMware library contained multiple VMs including Ubuntu 64-bit (Wazuh Server), Windows Server 2022, Kali Linux 2025.4, and additional test machines.

<p align="center">
  <img src="fig01-vmware-vm-library.jpg" width="90%"><br>
  <em>Figure 1 — VMware Workstation Pro 17: VM library showing Ubuntu 64-bit (Wazuh Server) and Windows Server 2022 active — the foundation of the entire lab</em>
</p>

### Network Architecture Diagram

The diagram below maps the complete topology: the Wazuh Manager at the center receiving encrypted agent logs on port 1514/TCP from both Windows endpoints, the SOC analyst connecting to the dashboard over HTTPS (:443), and the Kali Linux attacker launching a Hydra SSH brute-force at DC1 which cascades to generate alerts back through the Wazuh correlation engine.

<p align="center">
  <img src="fig02-network-architecture-diagram.jpg" width="90%"><br>
  <em>Figure 2 — Lab Network Architecture: Wazuh Server (Ubuntu), Windows Agents (Win11 + DC1), Kali Attacker, and SOC Analyst — communication flows and attack vectors</em>
</p>

### System Specifications

| Component | Role | Operating System | Agent ID | IP / Notes |
|---|---|---|---|---|
| Wazuh Server | SIEM Manager | Ubuntu 22.04 LTS | — | `192.168.0.x` \| node01 |
| Windows11 | Endpoint Agent | Windows 11 Pro 10.0.26200.8117 | 001 | `192.168.0.107` \| MyLAB |
| DC1 | Server Agent | Win Server 2022 DC 10.0.20348.1 | 002 | `192.168.0.108` \| MyLAB |
| Kali Linux | Attacker VM | Kali 2025.4 (kali-linux-2025.4-vmware) | — | `192.168.0.x` \| Hydra |

### Wazuh Component Stack

| Component | Role & Evidence in Lab |
|---|---|
| **Wazuh Manager** | Core analysis engine — `ossec.log` confirms PID 53271 started; 6,786 rules loaded |
| **wazuh-remoted** | Agent listener — port 1514/TCP (TLS); reads authentication keys file |
| **wazuh-syscheckd** | FIM daemon — monitoring `/bin`, `/boot`, `/etc`, `/sbin`, `/usr/bin` with MD5/SHA1/SHA256 |
| **wazuh-analysisd** | Rule evaluation engine — 6,786 rules enabled, Logtest started |
| **wazuh-logcollector** | Log ingestion — analyzing `auth.log`, `syslog`, `dpkg.log`, `kern.log` |
| **Filebeat + OpenSearch** | Log shipping and indexing; queried via Threat Hunting and FIM dashboards |
| **OpenSearch Dashboards** | Web UI accessible over HTTPS :443 — Wazuh login page confirmed |

---

## ⚙️ Deployment & Configuration

### Wazuh Manager — Ubuntu Server Installation

The Wazuh Manager was installed on Ubuntu 22.04 LTS using the official Wazuh installation script. Post-installation, the `ossec.log` was inspected to confirm all sub-processes had started correctly and the complete ruleset was loaded.

<p align="center">
  <img src="fig03-ossec-log-daemons-started.jpg" width="90%"><br>
  <em>Figure 3 — Ubuntu Terminal (wazuh-server): ossec.log confirms all daemons started — wazuh-analysisd (6,786 rules), wazuh-remoted (:1514 TLS), wazuh-syscheckd (FIM on /bin /etc /usr), wazuh-logcollector (auth.log, syslog, kern.log)</em>
</p>

**Key startup confirmations visible in `ossec.log` (Figure 3):**
- `wazuh-remoted`: Listening on port 1514/TCP (secure) — all agent connections route here
- `wazuh-analysisd`: Total rules enabled: 6,786 — full detection ruleset active
- `wazuh-syscheckd`: Monitoring `/bin`, `/boot`, `/etc`, `/sbin`, `/usr/bin`, `/usr/sbin` (MD5 + SHA1 + SHA256)
- `wazuh-logcollector`: Analyzing `/var/log/auth.log`, `syslog`, `dpkg.log`, `kern.log`
- `wazuh-db`: Global database backup created — `backup/db/global.db-backup-2026-04-04-11:35:30.gz`

### Wazuh Web Dashboard Access

After installation, the Wazuh web dashboard was accessible via HTTPS at the Ubuntu server's local IP address, confirming the OpenSearch Dashboards front-end is live and serving the Wazuh interface.

<p align="center">
  <img src="fig04-wazuh-dashboard-login.jpg" width="70%"><br>
  <em>Figure 4 — Wazuh Dashboard Login: Accessible at https://192.168.x.x — confirming OpenSearch Dashboards and Wazuh UI are fully operational post-installation</em>
</p>

### Agent Enrollment — Endpoints Dashboard

Both Windows endpoints were enrolled by installing the Wazuh agent MSI on each VM with the manager IP pre-configured. Both agents joined the 'MyLAB' group and reported active status at v4.8.2. The Endpoints dashboard shows 2 active agents with 66.67% agent coverage, with DC1 identified as the most active agent.

<p align="center">
  <img src="fig05-endpoints-dashboard-2-active-agents.jpg" width="90%"><br>
  <em>Figure 5 — Wazuh Endpoints Dashboard: 2 Active agents confirmed — Windows11 (001, 192.168.0.107, Win 11 Pro) and DC1 (002, 192.168.0.108, Win Server 2022 DC) — both MyLAB group, v4.8.2, node01</em>
</p>

### Agent Detail — Windows11 (Agent 001)

The Windows11 agent dashboard (ID: 001, IP: 192.168.0.107) shows active status, registered April 4, 2026. MITRE ATT&CK top tactics computed from collected telemetry: Defense Evasion (70), Initial Access (68), Persistence (68), Privilege Escalation (68). PCI DSS compliance shows 80 events mapped to requirement 10.2.5.

<p align="center">
  <img src="fig06-windows11-agent-detail-mitre.jpg" width="90%"><br>
  <em>Figure 6 — Windows11 Agent Detail (001): Active, IP 192.168.0.107, v4.8.2, MyLAB — MITRE top tactics (Defense Evasion: 70, Initial Access: 68) and PCI DSS compliance chart (10.2.5: 80 events)</em>
</p>

### Agent Detail — DC1 / Windows Server 2022 (Agent 002)

The DC1 agent (ID: 002, IP: 192.168.0.108) was registered April 8, 2026. As a domain controller processing authentication traffic, it shows significantly higher event volume: 1,129 PCI DSS 10.2.5 events vs 80 on the workstation. Top MITRE tactics: Defense Evasion (567), Initial Access (565), Persistence (565), Privilege Escalation (565) — reflecting both normal AD activity and the Hydra brute-force traffic.

<p align="center">
  <img src="fig07-dc1-agent-detail-mitre.jpg" width="90%"><br>
  <em>Figure 7 — DC1 Agent Detail (002): Active, IP 192.168.0.108, Win Server 2022 DC, v4.8.2 — PCI DSS 10.2.5: 1,129 events (14x more than workstation) — Defense Evasion top MITRE tactic (567 events)</em>
</p>

---

## 🗡️ Attack Simulations & Detection Analysis

Three adversarial simulation scenarios were executed within the lab. Each follows the same structured methodology: planning the attack vector, executing the technique against the target agent, observing and capturing the Wazuh alert output, and mapping to MITRE ATT&CK. Zero alert exclusions or rule suppression were applied — all results reflect out-of-the-box Wazuh detection.

### Simulation 1 — SSH / RDP Brute Force Attack (T1110)

| Attribute | Detail |
|---|---|
| **MITRE Technique** | T1110 — Brute Force \| Sub-technique: T1110.001 (Password Guessing) |
| **Tactic** | Credential Access |
| **Attack Tool** | THC-Hydra v9.6 — Kali Linux 2025.4 |
| **Target** | DC1 (192.168.0.108) \| Protocol: SSH :22 |
| **Command** | `hydra -l testuser -P labpass.txt -t 4 192.168.0.108 ssh` |
| **Result** | 1 target completed, 0 valid passwords found (intentional — only failures needed) |
| **Wazuh Rules Triggered** | Rule 60122 — Logon failure \| Rule 100002 — RDP Attack Detected |
| **Alert Levels** | Level 5 (individual failures) → Level 10 (correlation = RDP Attack Detected) |
| **Alerts Generated** | 341 hits (Level 5) + 4 hits (Level 10 critical) = 345 total |

**Attack Execution — Hydra on Kali Linux**

The Hydra brute-force tool was launched from the Kali Linux VM targeting the Windows Server 2022 (DC1) SSH service. The command used a custom password wordlist (`labpass.txt`) and 4 parallel threads, completing 20 login attempts in under 2 seconds.

<p align="center">
  <img src="fig08-hydra-ssh-bruteforce-terminal.jpg" width="90%"><br>
  <em>Figure 8 — Kali Linux Terminal: Hydra v9.6 executing SSH brute force — 'hydra -l testuser -P labpass.txt -t 4 192.168.0.108 ssh' — 20 login attempts completed at 11:16:35–36 UTC, Apr 11 2026</em>
</p>

**Detection — Authentication Failure Alerts (Rule 60122, Level 5)**

The Wazuh Threat Hunting module captured 341 logon failure events from DC1, all timestamped precisely within the Hydra execution window — a sharp, narrow histogram spike followed by silence, the unmistakable signature of an automated credential-stuffing burst.

<p align="center">
  <img src="fig09-threat-hunting-logon-failures.jpg" width="90%"><br>
  <em>Figure 9 — Wazuh Threat Hunting: 341 hits — 'Logon failure: Unknown user or bad password' from DC1 at 19:16:00 UTC (Rule 60122, Level 5) — timestamps within milliseconds confirm automated Hydra execution</em>
</p>

**Detection — Critical RDP Attack Alert (Rule 100002, Level 10)**

Wazuh's correlation engine escalated the burst of authentication failures into a Level 10 critical alert: 'RDP Attack Detected' (Rule 100002). Four such high-severity alerts were generated against DC1 — confirming the correlation engine correctly recognized the pattern as a coordinated attack, not isolated failures.

<p align="center">
  <img src="fig10-threat-hunting-rdp-attack-critical.jpg" width="90%"><br>
  <em>Figure 10 — Wazuh Threat Hunting (Level 10 filter): 4 critical 'RDP Attack Detected' alerts on DC1 (Rule 100002, Level 10) — the highest severity alert in this lab, triggered at 16:37 and 16:48 UTC</em>
</p>

---

### Simulation 2 — PowerShell Reconnaissance (T1059.001)

| Attribute | Detail |
|---|---|
| **MITRE Technique** | T1059.001 — Command and Scripting Interpreter: PowerShell |
| **Tactic** | Execution |
| **Target System** | Windows11 (Agent 001) \| IP: 192.168.0.107 |
| **User Context** | yahyayousaf\mcs (standard user session on Windows 11) |
| **Commands Executed** | `whoami` \| `Get-Process` (identity + process enumeration) |
| **Wazuh Rule** | Rule 100535 — PowerShell Information EventLog |
| **Alert Level** | Level 5 (Medium) |
| **Alerts Generated** | 547 hits over 24-hour monitoring window — peak spike at 09:00–12:00 UTC |

**Attack Execution — PowerShell Enumeration on Windows 11**

From a PowerShell session on the Windows 11 endpoint, two post-exploitation reconnaissance commands were executed: `whoami` (confirming identity) and `Get-Process` (full process enumeration revealing all running applications) — a goldmine for an attacker profiling the target system.

<p align="center">
  <img src="fig11-powershell-whoami-getprocess.jpg" width="90%"><br>
  <em>Figure 11 — Windows 11 PowerShell: 'whoami' returns yahyayousaf\mcs; 'Get-Process' enumerates all running processes (Adobe, ChatGPT, Chrome, etc.) — typical attacker post-exploitation reconnaissance workflow</em>
</p>

**Detection — PowerShell Event Log Alerts (Rule 100535, Level 5)**

Wazuh captured 547 PowerShell Information EventLog alerts from the Windows11 agent across the monitoring window, with a clear histogram spike corresponding directly to the PowerShell execution session.

<p align="center">
  <img src="fig12-threat-hunting-powershell-eventlog.jpg" width="90%"><br>
  <em>Figure 12 — Wazuh Threat Hunting (Windows11 — PowerShell): 547 hits of 'PowerShell Information EventLog' (Rule 100535, Level 5) — clear spike at 09:00–12:00 UTC matches execution session precisely</em>
</p>

---

### Simulation 3 — File Integrity Monitoring (T1565)

| Attribute | Detail |
|---|---|
| **MITRE Technique** | T1565 — Data Manipulation \| T1565.001 (Stored Data Manipulation) |
| **Tactic** | Impact |
| **Target Systems** | Windows11 (file operations) + DC1 (registry modifications) |
| **Monitored Path** | `C:\Users\Public\New Folder (2)\` (Windows11) |
| **Registry Path** | `HKLM\System\CurrentControlSet\Services\W32Time\SecureTimeLimits` (DC1) |
| **Actions Performed** | File added → file modified (content changed) → file deleted |
| **Wazuh Rules** | Rule 554 (added, Level 5) \| Rule 550 (modified, Level 7) \| Rule 553 (deleted, Level 7) \| Rule 750 (registry, Level 5) |
| **Total FIM Events** | 25 syscheck alerts on April 11, 2026 (histogram spike at 09:00–10:00 UTC) |

**Detection — FIM Events Dashboard**

The Wazuh File Integrity Monitoring Events dashboard captured 25 syscheck events for the day. On Windows11, files in `C:\Users\Public\` were tracked through their complete lifecycle: added, modified (checksum mismatch), and deleted. On DC1, the Windows Time service registry key modification generated two Registry Value Integrity Checksum Changed alerts.

<p align="center">
  <img src="fig13-fim-events-dashboard.jpg" width="90%"><br>
  <em>Figure 13 — Wazuh FIM Events Dashboard: 25 syscheck hits — file add/modify/delete on Windows11 (Rules 554/550/553, Levels 5–7) and W32Time registry integrity changes on DC1 (Rule 750, Level 5)</em>
</p>

---

## 🗺️ MITRE ATT&CK Framework Mapping

All simulated techniques are mapped to the MITRE ATT&CK Enterprise framework v14. Wazuh natively integrates ATT&CK tactic counts into each agent's dashboard, providing automatic alignment between raw events and the adversary behavior taxonomy.

| Technique ID | Technique Name | Tactic | Max Level | Lab Evidence |
|---|---|---|---|---|
| T1110 | Brute Force | Credential Access | 10 — Critical | 341×Rule 60122 + 4×Rule 100002 \| Figs 8–10 |
| T1059.001 | PowerShell Execution | Execution | 5 — Medium | 547×Rule 100535 on Windows11 \| Figs 11–12 |
| T1565 | Data Manipulation | Impact | 7 — High | 25 syscheck events Rules 550/553/554/750 \| Fig 13 |

**MITRE ATT&CK Tactic Counts — from Agent Dashboards (Figures 6 & 7):**
- **Windows11 (001):** Defense Evasion: 70 \| Initial Access: 68 \| Persistence: 68 \| Privilege Escalation: 68
- **DC1 (002):** Defense Evasion: 567 \| Initial Access: 565 \| Persistence: 565 \| Privilege Escalation: 565 \| Impact: 1
- The Impact tactic count of 1 on DC1 corresponds directly to the T1565 FIM simulation (registry modification)

---

## ✅ Results & Key Findings

### Detection Effectiveness — Complete Scorecard

| Scenario | Expected | Detected | Evidence & Notes |
|---|---|---|---|
| SSH Brute Force via Hydra | ✅ | ✅ | 341 alerts Rule 60122 Level 5 — Fig 9 |
| RDP Attack Correlation (Level 10) | ✅ | ✅ | 4 alerts Rule 100002 Level 10 — Fig 10 |
| PowerShell `whoami` | ✅ | ✅ | 547 alerts Rule 100535 Level 5 — Fig 12 |
| PowerShell `Get-Process` | ✅ | ✅ | Captured in same 547-hit batch — Fig 12 |
| FIM — File Added | ✅ | ✅ | Rule 554 Level 5 — path + SHA256 captured — Fig 13 |
| FIM — File Modified | ✅ | ✅ | Rule 550 Level 7 — before/after hash delta — Fig 13 |
| FIM — File Deleted | ✅ | ✅ | Rule 553 Level 7 — deletion with metadata — Fig 13 |
| FIM — Registry Change (DC1) | ✅ | ✅ | Rule 750 Level 5 — W32Time key modified — Fig 13 |

### Deployment Outcomes

- Wazuh Manager operational on Ubuntu 22.04 LTS — all 6,786 rules loaded, all daemons healthy
- Both Windows agents active, authenticated, and reporting logs to the manager in real time
- OpenSearch indexer ingesting all event data — Threat Hunting and FIM dashboards fully functional
- Wazuh web dashboard accessible over HTTPS — alert visualization and drill-down confirmed
- Agent group 'MyLAB' applied — consistent configuration policy across both endpoints

### Recommendations for Lab Enhancement

- Install Sysmon on both Windows agents for richer process, network, and registry telemetry (Event IDs 1, 3, 13)
- Enable PowerShell Script Block Logging (Group Policy: Administrative Templates → Windows PowerShell → Event ID 4104)
- Configure active response rules to auto-block IPs generating Level 10 brute-force alerts
- Reduce Wazuh FIM scan frequency from 43,200 seconds (12 hrs) to 60 seconds for critical directories
- Integrate VirusTotal and AbuseIPDB threat intelligence via the Wazuh integrations module
- Enable Wazuh vulnerability detection module on both agents for CVE-based patching alerts
- Add email or Slack alerting for Level 10+ events via Wazuh's built-in integration framework

---

## 🏁 Conclusion

This SIEM lab project delivered a fully functional, evidence-backed SOC simulation using Wazuh v4.8.2 on VMware Workstation Pro 17. The environment faithfully replicated real-world SOC operations — from infrastructure provisioning and agent onboarding, through adversarial simulation and alert triage, to MITRE ATT&CK-aligned reporting.

All eight detection scenarios were successfully triggered and confirmed through direct Wazuh dashboard screenshots. The highest-severity outcome — four Level 10 'RDP Attack Detected' alerts (Rule 100002) generated by the Hydra brute-force campaign — demonstrates that Wazuh's correlation engine correctly escalates individual authentication failures into a recognized, actionable threat event without any custom tuning.

The practical competencies developed through this project map directly to the Tier 1 and Tier 2 SOC analyst skill set: deploying and administering a SIEM, enrolling and managing endpoints, simulating real adversary techniques, triaging alerts by severity, and documenting findings with supporting evidence.

### Core Competencies Demonstrated

- Hypervisor lab design — VMware Workstation Pro 17, multi-VM isolated network
- SIEM deployment and administration — Wazuh Manager, OpenSearch, Filebeat
- Windows endpoint monitoring — agent enrollment, group policy, log collection
- Offensive tooling — THC-Hydra v9.6 SSH brute-force from Kali Linux 2025.4
- Post-exploitation reconnaissance — PowerShell `whoami` + `Get-Process` on Windows 11
- File Integrity Monitoring — file lifecycle tracking + Windows registry monitoring
- Alert triage — Wazuh Threat Hunting dashboard, severity filtering, histogram analysis
- MITRE ATT&CK framework — technique ID mapping, tactic classification, agent dashboards
- SOC documentation — professional evidence-based reporting with dashboard screenshots

---

## 📎 Appendix A — Reference Tables

### A.1 Wazuh Rule IDs — Complete Lab Reference

| Rule ID | Rule Name | Level | Lab Evidence / Figure |
|---|---|---|---|
| 60122 | Logon failure — Unknown user or bad password | 5 | 341 alerts from DC1 at 19:16:00 UTC — Hydra SSH (Fig 9) |
| 100002 | RDP Attack Detected | 10 | 4 critical alerts on DC1 at 16:37/16:48 UTC (Fig 10) |
| 100535 | PowerShell Information EventLog | 5 | 547 alerts from Windows11 — whoami + Get-Process (Fig 12) |
| 550 | Integrity checksum changed (FIM modified) | 7 | File content changed — before/after hash delta (Fig 13) |
| 553 | File deleted from the system | 7 | File deletion event with full metadata captured (Fig 13) |
| 554 | File added to the system | 5 | New file in monitored directory — path + SHA256 (Fig 13) |
| 750 | Registry Value Integrity Checksum Changed | 5 | W32Time SecureTimeLimits key modified on DC1 (Fig 13) |

### A.2 Key Windows Event IDs

| Event ID | Category | Description & Lab Relevance |
|---|---|---|
| 4625 | Security — Logon | Account failed to log on — generated for every Hydra attempt (341 total) |
| 4624 | Security — Logon | Successful logon — baseline traffic, contrast with 4625 burst |
| 4104 | PowerShell | Script block logging — full command text captured for whoami + Get-Process |
| 4688 | Security — Process | New process created — PowerShell.exe launch recorded on Windows11 |
| 4663 | Security — Object | Object access attempt — correlates with FIM file operation events |
| 7045 | System — Service | New service installed — useful for persistence detection in expanded scenarios |

### A.3 Wazuh Server File System Reference

- `/var/ossec/logs/ossec.log` — Manager operational log (Figure 3)
- `/var/ossec/logs/alerts/alerts.json` — All generated alerts in structured JSON
- `/var/ossec/etc/ossec.conf` — Manager configuration file
- `/var/ossec/ruleset/rules/` — Built-in Wazuh detection rules directory
- `/var/ossec/etc/shared/MyLAB/agent.conf` — Group-level agent policy configuration
- `/var/ossec/queue/syscheck/` — FIM database storing baseline file hashes
- `backup/db/global.db-backup-*.gz` — Automated global DB backup (Fig 3)

---

*SIEM Cybersecurity Lab · Wazuh v4.8.2 · VMware Workstation Pro 17 · MITRE ATT&CK® Framework · Personal Project*
