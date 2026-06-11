# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/rf.h

Source group: `group-002879-983bcba12ef4`
Grouped report: `Docs/researches/groups/group-002879-983bcba12ef4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/rf.h`
Small interface header for the RF6052-specific RTL8821AE routines. It exposes the public entry points used elsewhere in the driver: bandwidth programming, CCK/OFDM TX power programming, and RF config, plus the per-byte clamp constant `RF6052_MAX_TX_PWR` (`0x3F`). Its only real dependency is `struct ieee80211_hw` and the surrounding RTL8821AE RF implementation. Integration role is straightforward: it defines the RF-control surface consumed by PHY/channel code. Study note: there is no internal state here; all policy lives in `rf.c`.
