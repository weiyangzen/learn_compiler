# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/hw.h

Source group: `group-002873-dfb019c00ee7`
Grouped report: `Docs/researches/groups/group-002873-dfb019c00ee7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/hw.h`
Purpose: public device-hardware header for RTL8723AE-specific ops.

Important symbols/configuration:
- Function prototypes for init, interrupt control, network type/QoS/beacon handling, channel access, RF on/off checking, security config, keys, BT coexist info, suspend/resume.
- `CHK_SVID_SMID` macro compares efuse subsystem IDs against literals.

Dependencies:
- Exposes types from rtlwifi/mac80211 (`struct ieee80211_hw`, `struct rtl_int`, `enum nl80211_iftype`, `struct ieee80211_sta`).

Integration role:
- Declares the entry points consumed by `sw.c`’s `rtl_hal_ops` table and by sibling source files.

Risks:
- Header guard name and API surface are simple, but the macro depends on a surrounding `rtlefuse` variable name, so it is context-sensitive.
- No inline documentation of which functions are lifecycle-critical versus optional.

Study notes:
- Use this as the API map for `hw.c`; almost every major hardware-facing capability is surfaced here.
