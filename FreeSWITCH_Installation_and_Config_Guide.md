# ![Company Logo](https://yourcompany.com/logo.png)
# Veritasi Homes — FreeSWITCH PBX Setup & Configuration Guide

**Project:** Internal VoIP PBX (FreeSWITCH)  
**Server:** `call-center-dev-0`  
**Private IP:** `10.150.10.60`  
**Public IP:** `98.158.158.164`  
**Prepared by:** IT & Telephony Configuration Team  
**Date:** October 2025  

---

## 📘 Overview

This document outlines the full setup and configuration process for **FreeSWITCH**, deployed on a Linux virtual machine (VM) for internal VoIP communication.

It covers:
- Installation & service management  
- SIP & RTP configuration  
- NAT and external IP mapping  
- Firewall rules and port exposure  
- Softphone registration and call testing  
- Backup and restore procedures  

---

## ⚙️ 1. Installation

**FreeSWITCH Directory Structure:**
```
/usr/local/freeswitch/
├── bin/              # binaries like fs_cli, freeswitch
├── conf/             # XML configurations
├── log/              # runtime logs
├── recordings/       # audio files
└── db/               # internal databases
```

**Start / Stop Commands:**
```bash
sudo systemctl start freeswitch
sudo systemctl status freeswitch
/usr/local/freeswitch/bin/fs_cli
```

---

## 🔒 2. Firewall Configuration (UFW / iptables)

**Required open ports:**
```bash
sudo ufw allow 22/tcp             # SSH
sudo ufw allow 5060/udp           # SIP UDP
sudo ufw allow 5080/udp           # Alternate SIP
sudo ufw allow 5066/tcp           # WebSocket (WS)
sudo ufw allow 7443/tcp           # Secure WebSocket (WSS)
sudo ufw allow 10000:20000/udp    # RTP media range
sudo ufw allow 8021/tcp           # Event Socket (optional)
sudo ufw allow 80,443,3000,8080/tcp
```

**Verify:**
```bash
sudo ufw status numbered
sudo iptables -L
```

---

## 🌐 3. Network Verification

**Check open ports:**
```bash
nmap -p 22,80,443,5060,5061,8080 10.150.10.60
sudo netstat -luntp
```

**Expected process bindings:**
- 10.150.10.60:5060 (UDP/TCP) → SIP
- 10.150.10.60:5066 (TCP) → WS
- 10.150.10.60:7443 (TCP) → WSS

---

## 🧩 4. FreeSWITCH Configuration

### **vars.xml**
```xml
<X-PRE-PROCESS cmd="set" data="default_password=ChangeThis123"/>
<X-PRE-PROCESS cmd="set" data="external_sip_ip=auto-nat"/>
<X-PRE-PROCESS cmd="set" data="external_rtp_ip=auto-nat"/>
```

### **sip_profiles/internal.xml**
```xml
<param name="ext-sip-ip" value="$${external_sip_ip}"/>
<param name="ext-rtp-ip" value="$${external_rtp_ip}"/>
<param name="rtp-start-port" value="10000"/>
<param name="rtp-end-port" value="20000"/>
<param name="rtp-timer-name" value="soft"/>
<param name="rtp-timeout-sec" value="300"/>
<param name="rtp-hold-timeout-sec" value="1800"/>
```

**Reload and rescan:**
```bash
/usr/local/freeswitch/bin/fs_cli -x "reloadxml"
/usr/local/freeswitch/bin/fs_cli -x "sofia profile internal rescan"
```

---

## 🔍 5. NAT and External IP Verification

**Check binding and external IP:**
```bash
/usr/local/freeswitch/bin/fs_cli -x "sofia status profile internal"
```

**Expected Output Example:**
```
RTP-IP      10.150.10.60
Ext-RTP-IP  98.158.158.164
SIP-IP      10.150.10.60
Ext-SIP-IP  98.158.158.164
BIND-URL    sip:mod_sofia@98.158.158.164:5060
```

---

## 📞 6. SIP Registration and Test Call

**Confirm registration:**
```bash
/usr/local/freeswitch/bin/fs_cli -x "sofia status profile internal reg"
```

**Check calls and codecs:**
```bash
/usr/local/freeswitch/bin/fs_cli -x "sofia status profile internal"
```

**Expected:**  
Both extensions (e.g., 1000 and 1005) appear as *Registered* and reachable.

---

## 🎧 7. Audio Troubleshooting Notes

- RTP ports appear closed in `nmap` unless a call is active.  
- Check logs using:
  ```bash
  /usr/local/freeswitch/bin/fs_cli -x "log level debug"
  ```
- One-way audio → usually a NAT or UDP forwarding issue.  
- Ensure SIP ALG is disabled on routers/firewalls.

---

## 💾 8. Backup and Restore

**Create a compressed backup:**
```bash
DATE=$(date +%F)
sudo tar -czf /usr/local/freeswitch_backup_${DATE}.tar.gz   /usr/local/freeswitch/conf /usr/local/freeswitch/db   /usr/local/freeswitch/recordings /usr/local/freeswitch/scripts
```

**Download via SCP:**
```bash
scp administrator@<server-ip>:/usr/local/freeswitch_backup_${DATE}.tar.gz .
```

**Restore:**
```bash
sudo systemctl stop freeswitch
sudo tar -xzf freeswitch_backup_YYYY-MM-DD.tar.gz -C /
sudo chown -R freeswitch:freeswitch /usr/local/freeswitch
sudo systemctl start freeswitch
```

---

## 🛠️ 9. Maintenance Tips

- Change public IP → FreeSWITCH re-discovers if `auto-nat` is set.  
- Reload NAT settings anytime:
  ```bash
  /usr/local/freeswitch/bin/fs_cli -x "reloadxml"
  /usr/local/freeswitch/bin/fs_cli -x "sofia profile internal rescan"
  ```
- Use `eval` to confirm current IPs:
  ```bash
  /usr/local/freeswitch/bin/fs_cli -x "eval $${external_sip_ip}"
  ```

---

## ✅ 10. Final Working State

| Feature | Status |
|----------|---------|
| SIP Registration | ✅ Two softphones (1000 & 1005) connected |
| NAT Mapping | ✅ auto-nat showing correct public IP |
| RTP Media | ✅ Two-way audio confirmed |
| Firewall | ✅ Ports open and reachable |
| Backup | ✅ Created and downloaded |

---

## 🧠 References

- [FreeSWITCH Wiki](https://freeswitch.org/confluence/)
- [Sofia SIP Profile Docs](https://freeswitch.org/confluence/display/FREESWITCH/Sofia+SIP+Profiles)
- [RTP NAT Configuration Guide](https://freeswitch.org/confluence/display/FREESWITCH/NAT)

---

## 👨🏽‍💻 Maintained by

**Veritasi IT & Telephony Infrastructure Team**  
📧 it.support@veritasihomes.com  
🌐 [www.veritasihomes.com](https://www.veritasihomes.com)
