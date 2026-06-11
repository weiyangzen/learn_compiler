# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/phy.c

Source group: `group-002882-d97f52f08d16`
Grouped report: `Docs/researches/groups/group-002882-d97f52f08d16_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/phy.c`
- Purpose: PHY/DM implementation covering DIG, false-alarm/RSSI statistics, EDCCA/adaptivity, CFO tracking, TX power table parsing and computation, RF read/write paths, table loaders, and path diversity.
- Important symbols/config:
  - Exported rate arrays `rtw_rate_section[]` and `rtw_rate_size[]` define canonical grouping of CCK/OFDM/HT/VHT rates and are reused in power/RA logic.
  - `db_invert_table` plus conversion helpers provide approximate dB<->linear RSSI math used by `rtw_phy_rf_power_2_rssi()`.
- Key control flow:
  - `rtw_phy_init()` seeds DIG history, CCK packet-detect state, adaptivity, CFO tracking, and TX path diversity defaults.
  - `rtw_phy_dynamic_mechanism()` is the runtime PHY maintenance pipeline: statistics -> DIG -> CCK PD -> RA tracking -> path diversity -> CFO/DPK/power tracking -> adaptivity.
  - DIG logic (`rtw_phy_dig*`) uses false alarms, min RSSI, history damping, and link state to bound and update IGI.
  - Table parsing uses `rtw_parse_tbl_phy_cond()` to interpret conditional register tables keyed by cut/pkg/interface/RFE, with `check_positive()` matching against `hal->phy_cond`.
  - TX power handling is substantial: parse per-rate offsets (`rtw_parse_tbl_bb_pg()`), parse regulatory limits (`rtw_parse_tbl_txpwr_lmt()`), cross-reference missing HT/VHT 5 GHz limits, then compute per-rate final power in `rtw_phy_get_tx_power_index()`.
  - RF access supports direct and SIPI paths via `rtw_phy_read_rf*()` and `rtw_phy_write_rf_reg*()`.
- Dependencies/integration: uses `main.h` state (`hal`, `dm_info`, `efuse`, `sar`, regulatory state), invokes firmware helpers for RA/RSSI/adaptivity updates, and consumes chip callbacks for false alarm stats, CCK PD, CFO, DPK, power tracking, and TX-path configuration.
- Risks:
  - Table parsing is highly data-driven; malformed table entries or wrong condition matching can silently skip required register writes.
  - TX power calculation combines base, per-rate offset, regulatory limit, SAR, DPD adjustments, and remnant corrections; sign mistakes or wrong rate-section mapping would directly affect RF output.
  - `rtw_phy_get_tx_power_limit()` walks `cch_by_bw`; stale bandwidth-channel bookkeeping from `main.c` would yield wrong limits.
  - DIG damping logic depends on rolling histories and magic thresholds, making regressions hard to reason about without runtime traces.
- Study notes: the best reading order is `rtw_phy_init()` -> `rtw_phy_dynamic_mechanism()` -> DIG helpers -> table parsers -> TX power functions. This file owns most of the driver’s radio calibration and runtime tuning policy.
