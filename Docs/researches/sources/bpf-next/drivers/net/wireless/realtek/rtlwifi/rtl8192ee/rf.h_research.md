# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/rf.h

Source group: `group-002870-09b82094e470`
Grouped report: `Docs/researches/groups/group-002870-09b82094e470_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/rf.h`
- Purpose: small public header for RF6052 helpers.
- Important symbols: `RF6052_MAX_TX_PWR`, `rtl92ee_phy_rf6052_set_bandwidth()`, `rtl92ee_phy_rf6052_config()`.
- Dependencies: expects shared rtlwifi/mac80211 types and bandwidth enums.
- Integration role: lets PHY code call the RF6052-specific implementation without exposing its internals.
- Risks: minimal API surface means most RF assumptions remain implicit in callers.
- Study notes: almost all substantive RF behavior is in `rf.c` and in the register tables loaded by `phy.c`.
