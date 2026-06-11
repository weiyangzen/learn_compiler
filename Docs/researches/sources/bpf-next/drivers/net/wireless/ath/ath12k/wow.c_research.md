# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wow.c

Source group: `group-002745-93b4d31b5abd`
Grouped report: `Docs/researches/groups/group-002745-93b4d31b5abd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wow.c`
Purpose: implements ath12k Wake-on-Wireless suspend/resume handling, including wake event programming, packet-pattern translation, preferred network offload, ARP/NS offload, GTK rekey offload, keepalive, and HIF suspend/resume sequencing.

Important symbols/configuration:
- `ath12k_wowlan_support` advertises cfg80211 WoWLAN capabilities; limits are sourced from `wmi.h` (`WOW_MIN_PATTERN_SIZE`, `WOW_MAX_PATTERN_SIZE`, `WOW_MAX_PKT_OFFSET`).
- `ath12k_wow_enable()` retries FW suspend up to `ATH12K_WOW_RETRY_NUM`, waiting on `ab->htc_suspend`.
- `ath12k_wow_wakeup()` sends host wake indication and waits on `ab->wow.wakeup_completed`.
- `ath12k_wow_convert_8023_to_80211()` rewrites userspace Ethernet WoW patterns into 802.11-native offsets/masks when RX decapsulation mode is native Wi-Fi.
- `ath12k_wow_pno_check_and_convert()` maps cfg80211 scheduled-scan requests into `wmi_pno_scan_req_arg`.
- Suspend/resume entry points: `ath12k_wow_op_suspend()`, `ath12k_wow_op_resume()`, `ath12k_wow_op_set_wakeup()`, `ath12k_wow_init()`.

Dependencies:
- Linux networking/IPv6 address APIs: `inetdevice.h`, `if_inet6.h`, `addrconf.h`, `ipv6.h`.
- ath12k subsystems: `mac.h`, `core.h`, `hif.h`, `debug.h`, `wmi.h`, `wow.h`.
- cfg80211/mac80211 WoWLAN request structures and net-detect semantics.

Integration role:
- Bridges cfg80211/mac80211 suspend requests into firmware WMI commands.
- Programs per-vdev WoW wake sources, NLO/PNO, ARP+NS offload, GTK rekey offload, keepalives, and RX hardware filtering before HIF suspend.
- On resume, unwinds offloads and wake state before restoring normal operation.

Risks:
- Suspend error unwinding is partial: cleanup re-removes wakeups, but some earlier actions may already have reached firmware.
- Most loops only act on default links (`deflink`), so multi-link handling is intentionally conservative.
- Uses `ath12k_ah_to_ar(ah, 0)` in suspend/resume ops, so the WoW path is anchored to radio 0 in this file.
- PNO setup warns on invalid plan count but does not fail immediately in that branch.
- Pattern conversion is offset-sensitive and easy to break if header assumptions change.

Study notes:
- Follow the suspend sequence in order: cleanup old state -> program wakeups -> protocol offloads -> drain TX -> set HW filter -> keepalive -> WoW enable -> IRQ disable -> HIF suspend.
- Resume reverses that ordering and escalates failures to restart state management.
