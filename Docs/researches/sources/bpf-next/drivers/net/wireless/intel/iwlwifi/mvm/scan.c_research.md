# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/scan.c

Source group: `group-002819-a89c4dc15770`
Grouped report: `Docs/researches/groups/group-002819-a89c4dc15770_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/scan.c`
- Purpose: scan command construction, scan configuration, runtime scan state management, and scan completion/abort handling for both legacy LMAC and newer UMAC firmware APIs, including scheduled scan, 6 GHz handling, adaptive dwell, EBS, OCE, and MEI-limited scans.
- Important symbols:
  - `struct iwl_mvm_scan_params` is the central request-normalization container used by both regular and scheduled scan paths.
  - `_iwl_mvm_single_scan_start()` and `iwl_mvm_sched_scan_start()` are the visible top-level start paths for regular and scheduled scans.
  - `iwl_mvm_build_scan_probe()` builds probe request contents, including optional random source MAC, DS Parameter Set insertion, and optional WFA TPC IE.
  - `iwl_mvm_build_scan_cmd()` selects LMAC vs UMAC and dispatches to version-specific builders such as `iwl_mvm_scan_umac_v12()` and `iwl_mvm_scan_umac_v14_and_above()`.
  - `iwl_mvm_config_scan()` / `iwl_mvm_legacy_config_scan()` send global scan configuration (`SCAN_CFG_CMD`).
  - `iwl_mvm_scan_stop()`, `iwl_mvm_scan_stop_wait()`, `iwl_mvm_umac_scan_abort()`, and `iwl_mvm_lmac_scan_abort()` implement stop/abort flow.
  - `iwl_mvm_rx_*scan*_notif()` handlers update driver state and notify `mac80211`/`cfg80211` when scans iterate, complete, or deliver survey data.
- Dependencies/configuration:
  - Depends on `cfg80211`/`mac80211` scan request types, schedule plans, 6 GHz collocated scan params, and channel/band definitions.
  - Firmware capability and command-version checks drive most behavior: UMAC vs LMAC, adaptive dwell variants, extended channel config, reduced config scan, 6 GHz passive scan, hidden 6 GHz scan, OCE, channel survey, new station API.
  - Uses many `mvm` state fields: `scan_status`, `scan_uid_status[]`, `scan_cmd`, `max_scans`, `last_ebs_successful`, `sched_scan_pass_all`, TCM pause/resume, LAR, MEI/CSME info, and 6 GHz passive-scan timestamps.
- Integration role: this file is the scanning control plane between cfg80211/mac80211 requests and the firmware’s multiple scan ABIs. It also mediates policy: traffic-aware scan type selection, P2P GO coexistence, EBS usage, 6 GHz PSC/passive logic, and ACS survey collection.
- Risks:
  - Version/API matrix is large; the code maintains multiple UMAC layouts plus LMAC, increasing ABI fragility.
  - Scan-state bookkeeping is easy to break: `scan_status`, per-UID statuses, stopping states, and notification ordering must stay consistent.
  - 6 GHz logic is dense and policy-heavy, especially PSC filtering, passive fallback, BSSID/short-SSID bitmap packing, and non-PSC pruning for scheduled scan.
  - The visible TODO in `iwl_mvm_max_scan_ie_len()` documents a known size-accounting mismatch for LMAC scan IEs.
  - Memory ownership changes mid-path in scheduled scan when channels are duplicated/pruned.
- Study notes:
  - Read in this order: scan type selection (`_iwl_mvm_get_scan_type()`), probe building, command building (`iwl_mvm_build_scan_cmd()`), then the notification/abort handlers.
  - Separate the code mentally into four layers: global scan config, request normalization, per-ABI command emitters, and runtime completion/stop state machine.
