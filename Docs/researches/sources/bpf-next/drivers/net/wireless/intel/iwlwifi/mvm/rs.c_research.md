# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/rs.c

Source group: `group-002818-4c8cb830363c`
Grouped report: `Docs/researches/groups/group-002818-4c8cb830363c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/rs.c`
- Purpose: host-driven rate scaling algorithm used when TLC offload is unavailable, plus registration glue for mac80211 `rate_control_ops`.
- Important symbols: `iwl_rates[]` maps logical rate indices to legacy/HT/VHT PLCP codes; `rs_tx_columns[]` defines the search graph across legacy/SISO/MIMO2, antenna, and SGI modes; `expected_tpt_*` tables drive throughput-based decisions; `rs_rate_scale_perform()` is the core active/search-table state machine; `rs_fill_lq_cmd()`/`rs_build_rates_table()` build firmware link-quality retry tables.
- Dependencies: mac80211 rate-control callbacks, TX status metadata, aggregation helpers, BT coexistence policy helpers, FW LQ command transport, and `rs_fw_get_max_amsdu_len()` from `rs-fw.c` for AMSDU sizing.
- Integration role: `iwl_mvm_rate_control_register()` exposes this algorithm to mac80211; `iwl_mvm_rs_rate_init()` switches between this driver algorithm and the FW-offload path; `iwl_mvm_tx_protection()` likewise dispatches to driver vs FW protection handling.
- Risks: the algorithm is table/threshold heavy and behavior depends on many constants; the driver path visibly handles legacy/HT/VHT/HE rate decoding but does not implement the EHT capability-building logic seen in `rs-fw.c`; stale-TX-status filtering via LQ color is essential and any mismatch can desync host state from firmware; TPC, STBC, and beamformer arbitration add many branchy corner cases.
- Study notes: the design uses two `iwl_scale_tbl_info` tables, one active and one exploratory, and only commits a new modulation “column” after measured throughput beats `last_tpt`; AMSDU enablement and BA-session startup are downstream consequences of rate decisions, not separate subsystems.
