# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/rf.c

Source group: `group-002870-09b82094e470`
Grouped report: `Docs/researches/groups/group-002870-09b82094e470_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/rf.c`
- Purpose: RF6052-specific radio configuration helper for the 8192EE, with bandwidth programming and RF-table loading.
- Important symbols: `rtl92ee_phy_rf6052_set_bandwidth()`, `rtl92ee_phy_rf6052_config()`, and internal `_rtl92ee_phy_rf6052_config_parafile()`.
- Dependencies: uses PHY state from `rtl_priv->phy`, BB/RF register helpers from `phy.c`, and RF configuration array loading through `rtl92ee_phy_config_rf_with_headerfile()`.
- Integration role: called from PHY bring-up and bandwidth changes to push RF-path configuration into the radio frontend after BB/MAC setup.
- Risks: only 20 MHz and 20/40 MHz cases are handled; unknown bandwidth just logs an error. Both RF paths reuse `rfreg_chnlval[0]` when programming bandwidth, so path-B-specific divergence is not modeled here.
- Study notes: this file is intentionally thin because most heavy lifting is in `phy.c` and the compiled RF arrays. Read it together with `phy_init_bb_rf_register_def()` and the RF table loader in `phy.c`.
