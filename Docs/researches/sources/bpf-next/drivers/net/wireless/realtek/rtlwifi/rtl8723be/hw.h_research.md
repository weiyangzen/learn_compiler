# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/hw.h

Source group: `group-002874-dc1577dd4b67`
Grouped report: `Docs/researches/groups/group-002874-dc1577dd4b67_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/hw.h`
- Purpose: public hardware-layer API for the BE driver.
- Important symbols: prototypes for init/disable/interrupt/beacon/QoS/channel/rate/security/BT-coexist functions and HW register dispatchers.
- Dependencies: rtlwifi core types (`ieee80211_hw`, `rtl_int`, `ieee80211_sta`, `nl80211_iftype`).
- Integration role: defines what the rest of rtlwifi can call into this hardware backend.
- Study notes: the header is thin; use it as an index into `hw.c`.
