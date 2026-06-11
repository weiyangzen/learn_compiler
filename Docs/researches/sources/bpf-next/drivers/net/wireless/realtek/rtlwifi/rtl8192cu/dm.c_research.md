# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/dm.c

Source group: `group-002866-02f67e2ff8ed`
Grouped report: `Docs/researches/groups/group-002866-02f67e2ff8ed_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/dm.c`
- Purpose: dynamic-management hook for TX power reduction based on received signal strength.
- Important symbols: `rtl92cu_dm_dynamic_txpower()` reads link state and undecorated smoothed PWDB, picks `TXHIGHPWRLEVEL_*`, calls `rtl92c_phy_set_txpower_level()`, then uses `dm_restorepowerindex()` / `dm_writepowerindex()` to apply overrides.
- Dependencies: shared rtlwifi DM state in `rtl_priv->dm`, MAC state from `rtl_mac`, channel state from `rtl_phy`, and power-write helpers declared in `dm.h`.
- Integration role: runtime power-control policy for CU, likely called from the DM watchdog via the HAL ops table in `sw.c`.
- Risks: threshold logic is asymmetric and stateful; `LEVEL2` handling exists in the writeback path but is never selected in this function; correctness depends on external maintenance of `undec_sm_pwdb` / `entry_min_undec_sm_pwdb`.
- Study notes: compare with RF power write paths in `rf.c`, which also honor `dynamic_txhighpower_lvl`.
