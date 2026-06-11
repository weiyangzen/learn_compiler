# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/scan.c

Source group: `group-002813-ca6dbfae8b82`
Grouped report: `Docs/researches/groups/group-002813-ca6dbfae8b82_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/scan.c`
- Purpose: builds, submits, aborts, and completes UMAC scan flows for regular, scheduled, netdetect-like, and internal MLO scans; also owns channel survey collection and traffic/load-aware scan policy.
- Important symbols: `enum iwl_mld_scan_type`, `scan_timing[]`, `struct iwl_mld_scan_params`, `iwl_mld_get_scan_type()`, `iwl_mld_scan_build_probe_req()`, `iwl_mld_scan_build_cmd()`, versioned handlers `iwl_mld_scan_umac_v17/v18`, notification handlers `iwl_mld_handle_scan_*()`, survey helpers `iwl_mld_handle_channel_survey_notif()` / `iwl_mld_mac80211_get_survey()`.
- Dependencies/integration: tightly coupled to mac80211/cfg80211 request types, MLO link/vif helpers, firmware scan command layouts from `fw/api/scan.h`, host command send/wait paths, and scan state stored in `mld->scan`. Statistics-derived traffic load from `stats.c` feeds scan fragmentation decisions.
- Risks: heavy policy branching around 6 GHz, PSC/non-PSC handling, EBS, fragmented scans, and P2P GO coexistence; several `TODO: CDB` markers show multi-radio behavior is incomplete; `iwl_mld_scan_cmd_set_channels()` zeroes PSC flags before later forcing passive for 6 GHz, so channel flag evolution is subtle and easy to misread.
- Study notes: follow the flow `_iwl_mld_single_scan_start()` -> `iwl_mld_scan_build_probe_req()` -> `iwl_mld_scan_build_cmd()` -> version handler -> firmware; then read `iwl_mld_handle_scan_complete_notif()` to see how UID/status bookkeeping closes the loop.
