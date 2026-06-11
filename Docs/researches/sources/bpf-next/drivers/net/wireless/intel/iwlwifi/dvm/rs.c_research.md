# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/rs.c

Source group: `group-002803-5f802870e3bc`
Grouped report: `Docs/researches/groups/group-002803-5f802870e3bc_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/rs.c`
- Purpose: implements the DVM rate-control algorithm registered with mac80211 as `rs_ops`, maintaining per-station/per-rate success windows, choosing fallback tables for firmware, and searching across legacy/SISO/MIMO2/MIMO3/SGI/antenna combinations.
- Important symbols/configuration: `iwl_rates[]` is the canonical rate/plcp/index mapping; `expected_tpt_*` tables encode throughput heuristics by PHY mode; `rs_collect_tx_data()` updates 62-packet sliding windows; `rs_rate_scale_perform()` is the main decision engine; `rs_fill_link_cmd()` builds firmware `iwl_link_quality_cmd`; `iwl_rs_rate_init()` seeds masks and initial state; debugfs hooks can force a fixed rate.
- Dependencies: consumes `struct iwl_lq_sta`/rate enums from `rs.h`; calls mac80211 rate-control entry points (`get_rate`, `tx_status`), BA session control (`ieee80211_start_tx_ba_session`), HT capability data from `sta->deflink`, and firmware LQ submission via `iwl_send_lq_cmd()`. It also reacts to BT coexistence state (`bt_traffic_load`, `bt_full_concurrent`) and HT40 allowance from `iwl_is_ht40_tx_allowed()`.
- Integration role: sits between mac80211 TX feedback and firmware retry tables. `rs_get_rate()` exports the currently chosen starting rate to mac80211, `rs_tx_status()` validates firmware/mac80211 status alignment, updates statistics, then possibly swaps the active/search table or pushes a new LQ command.
- Risks: many band/index conversions are fragile, especially HT-vs-legacy and 2.4 GHz vs 5 GHz offsets; “60M” is a compatibility placeholder with explicit FIXME comments; greenfield is hard-disabled because of a known SGI/SISO bug; search/active table state, missed-rate resync, and BT coexistence branches create a large implicit state machine.
- Study notes: trace the lifecycle `iwl_rs_rate_init()` -> `rs_initialize_lq()` -> `rs_fill_link_cmd()` -> `rs_get_rate()`/`rs_tx_status()`. For behavior analysis, focus on `rate_n_flags_from_tbl()`, `rs_get_tbl_info_from_mcs()`, and the four `rs_move_*_to_other()` mode-switch routines.
