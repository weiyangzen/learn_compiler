# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/rs.h

Source group: `group-002803-5f802870e3bc`
Grouped report: `Docs/researches/groups/group-002803-5f802870e3bc_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/rs.h`
- Purpose: shared type/constant header for DVM rate scaling, defining rate indexes/PLCP values, thresholds, action enums, and the per-station/per-table state containers used by `rs.c`.
- Important symbols/configuration: `struct iwl_rate_info`, `iwl_rates[]` indexing enums, rate masks, HT/legacy PLCP encodings, transition thresholds (`IWL_RATE_*`, `IWL_*_FAILURE_LIMIT`, `IWL_*_TABLE_COUNT`), mode-switch action enums, and the core structs `iwl_rate_scale_data`, `iwl_scale_tbl_info`, `iwl_traffic_load`, `iwl_lq_sta`.
- Dependencies: includes mac80211, `iwl-config.h`, and `commands.h`; `iwl_lq_sta` embeds firmware-facing `struct iwl_link_quality_cmd`, making this header the contract between the rate algorithm and station-management code.
- Integration role: central schema for rate control. `sta.c` allocates/stores LQ commands and `rs.c` mutates the embedded `lq_info[]`, load tracking, and masks using these definitions.
- Risks: several definitions are marked FIXME, especially the fake `IWL_RATE_60M_*` compatibility entries; success ratios are scaled by `128 * percent`, which is easy to misuse; action enums are tightly coupled to switch loops in `rs.c`, so reordering would silently break behavior.
- Study notes: keep the distinction clear between IEEE rate values, firmware PLCP values, and algorithm indexes. `first_antenna()` and the `is_*()` macros are small but heavily relied on by the main algorithm.
