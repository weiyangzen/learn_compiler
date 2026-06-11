# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/mac.h

Source group: `group-002735-2d5f2504f567`
Grouped report: `Docs/researches/groups/group-002735-2d5f2504f567_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/mac.h`
- Purpose: public MAC-layer header for ath11k; centralizes capability bit definitions, scan/11d constants, bandwidth/NSS helpers, and function declarations used across the driver.
- Important symbols: `ATH11K_KICKOUT_THRESHOLD`; keepalive constants deliberately set high so hostapd owns behavior; HT/VHT capability bitfields such as `WMI_HT_CAP_*`, `WMI_VHT_CAP_*`; OBSS-PD threshold flags; `ATH11K_SCAN_11D_INTERVAL`.
- Dependencies: `mac80211`, `cfg80211`, and local `wmi.h`; almost every prototype bridges ath11k internals to cfg80211/mac80211 or firmware WMI encodings.
- Integration role: declares the MAC registration lifecycle (`allocate/register/unregister/destroy`), vif/pdev lookup helpers, scan completion hooks, TX/RX rate conversion helpers, beacon handling, keepalive programming, and firmware stats/TPC fill routines.
- Risks/study notes: this file is effectively ABI glue inside the driver; many bit definitions must exactly match firmware expectations. The capability defaults (`WMI_*_DEFAULT_ALL`) and bandwidth/RU/GI translation helpers are good entry points for understanding host/firmware feature negotiation.
