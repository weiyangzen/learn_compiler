# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/phy.c

Source group: `group-002866-02f67e2ff8ed`
Grouped report: `Docs/researches/groups/group-002866-02f67e2ff8ed_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/phy.c`
- Purpose: CU PHY/RF register access backend, MAC/BB/RF table loading, bandwidth switching, BB enable, LC calibration, and RF power-state transitions.
- Important symbols: `rtl92cu_phy_query_rf_reg()/set_rf_reg()` abstract serial RF access; `rtl92cu_phy_bb_config()` and `_rtl92cu_phy_config_*_with_headerfile()` load table-driven MAC/BB/PG config; `rtl92cu_phy_set_bw_mode_callback()` applies 20/40 MHz changes to MAC/BB/RF; `_rtl92cu_phy_lc_calibrate()` performs LC calibration; `rtl92cu_phy_set_rf_power_state()` handles ERFON/ERFOFF/ERFSLEEP transitions.
- Dependencies: shared rtlwifi PHY machinery from `phy_common.h`, DM/FW helpers, local `table.h` register arrays, and CE PHY definitions included through `phy.h`.
- Integration role: hardware-programming backend behind HAL ops in `sw.c`; called during init, channel changes, bandwidth changes, and power transitions.
- Risks: extensive register magic and silent table-driven behavior; `_rtl92cu_phy_set_rf_power_state()` references PCI ring structures (`rtl_pci_priv`, `rtl8192_tx_ring`) even though CU is USB-facing, suggesting shared code reuse with potential conceptual mismatch.
- Study notes: table-driven loaders are the main path; the explicit code mostly sequences when those tables apply and how dynamic state changes are committed.
