# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/hw.h

Source group: `group-002877-c77c56d32509`
Grouped report: `Docs/researches/groups/group-002877-c77c56d32509_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/hw.h`

- Purpose: public header for the RTL8821AE hardware-control layer.
- Important symbols/configuration:
  - Declares the driver-facing lifecycle/API entry points: `rtl8821ae_hw_init`, `rtl8821ae_card_disable`, `rtl8821ae_read_eeprom_info`, interrupt control, network type, QoS, beacon programming, rate updates, security, BT init, WoWLAN pattern programming.
  - Exposes two underscore-prefixed beacon helpers, `_rtl8821ae_stop_tx_beacon` and `_rtl8821ae_resume_tx_beacon`, so they are not truly private to `hw.c`.
- Dependencies:
  - Relies on types defined elsewhere: `struct ieee80211_hw`, `struct ieee80211_sta`, `struct rtl_int`, `struct rtl_wow_pattern`, `enum nl80211_iftype`, `enum led_ctl_mode`.
  - No local constants or structs are defined here.
- Integration role:
  - Serves as the narrow interface between `hw.c` and the rest of the rtl8821ae subdriver.
  - The export list matches the major operational hooks a core rtlwifi ops table would need.
- Risks:
  - Minimal encapsulation: exposing underscore-prefixed helpers suggests internal implementation details may leak across compilation units.
  - Header contains only declarations, so ABI/usage constraints must be learned from callers and `hw.c`.
- Study notes:
  - Use this file as the index of supported hardware operations.
  - Compare declarations against `hw.c` definitions to spot what is intentionally exported vs file-local static logic.
