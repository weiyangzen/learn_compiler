# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/rf.c

Source group: `group-002869-60a6ed40fa8e`
Grouped report: `Docs/researches/groups/group-002869-60a6ed40fa8e_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/rf.c`
- Purpose: RF-table loading and cross-PHY power gating for RTL8192DU.
- Important symbols/config: `rtl92du_phy_enable_anotherphy()` temporarily powers the sibling PHY so one MAC can program the other PHY’s radio tables; `rtl92du_phy_powerdown_anotherphy()` undoes that; `rtl92du_phy_rf6052_config()` orchestrates radio A/B table loading for single-PHY and dual-MAC/dual-PHY topologies.
- Dependencies: relies on PHY register definitions in `rtlpriv->phy.phyreg_def`, BB/RF register helpers, `phy.h` table-loading entry point `rtl92du_phy_config_rf_with_headerfile()`, and mode/band flags in `rtl_hal`.
- Integration role: this is the RF configuration backend called by `rtl92du_phy_rf_config()` in `phy.c`.
- Risks: the logic rewrites `rfpath` mid-loop and reuses path A to load `radiob_txt` in some dual-PHY cases; that is hard to reason about and easy to break. It also toggles `during_mac*init_*` flags as global side channels, so reentrancy would be dangerous.
- Study notes: follow the three topology cases in `rtl92du_phy_rf6052_config()` first: normal single-PHY, MAC0-on-2G dual-PHY bootstrap, and MAC1-on-5G dual-PHY bootstrap.
