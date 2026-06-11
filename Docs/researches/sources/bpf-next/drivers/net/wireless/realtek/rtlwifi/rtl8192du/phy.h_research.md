# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/phy.h

Source group: `group-002869-60a6ed40fa8e`
Grouped report: `Docs/researches/groups/group-002869-60a6ed40fa8e_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/phy.h`
- Purpose: public PHY/RF interface for the RTL8192DU subdriver.
- Important symbols/config: declares exported BB/RF accessors, init/config hooks, channel/bandwidth switching, power-state control, IQK/LCK entry points, and PA bias setup.
- Dependencies: uses `struct ieee80211_hw`, `enum nl80211_channel_type`, `enum rf_content`, `enum radio_path`, and `enum rf_pwrstate` from included driver/mac80211 headers.
- Integration role: binds `phy.c` into other RTL8192DU units; `sw.c` wires many of these functions into `rtl_hal_ops`.
- Risks: header is thin and purely declarative, so correctness depends on external consumers matching the sequencing expectations in `phy.c`.
- Study notes: useful as the smallest exported surface of the RTL8192DU PHY layer.
