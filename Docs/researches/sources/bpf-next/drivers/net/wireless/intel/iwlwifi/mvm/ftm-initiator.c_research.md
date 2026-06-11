# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/ftm-initiator.c

Source group: `group-002815-098ca1a23aa8`
Grouped report: `Docs/researches/groups/group-002815-098ca1a23aa8_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/ftm-initiator.c`
- Purpose: implements FTM initiator request construction, firmware command version selection, response parsing, optional RTT smoothing, and PASN-secured ranging state for `iwlmvm`.
- Important symbols:
  - State structs: `iwl_mvm_loc_entry` caches LCI/civic report blobs; `iwl_mvm_smooth_entry` tracks per-peer RTT smoothing; `iwl_mvm_ftm_pasn_entry` stores secured-ranging material and packet numbers.
  - Lifecycle: `iwl_mvm_ftm_start()`, `iwl_mvm_ftm_abort()`, `iwl_mvm_ftm_restart()`, `iwl_mvm_ftm_reset()`.
  - Versioned builders: `iwl_mvm_ftm_start_v5/v7/v8/v9/v11/v12/v13/v14` and matching `iwl_mvm_ftm_put_target_*()` encode firmware ABI drift across `TOF_RANGE_REQ_CMD` revisions.
  - Response side: `iwl_mvm_ftm_range_resp()`, `iwl_mvm_ftm_lc_notif()`, `iwl_mvm_ftm_get_range_resp_ver()`, `iwl_mvm_ftm_resp_size_validation()`.
- Configuration and behavior knobs are mostly compile-time/macros from `constants.h`: smoothing enable/alpha/age/thresholds, algorithm choice, dynamic ACK, secure LTF, NDP/LTF limits, non-trigger-based measurement timing. Runtime feature gates use firmware APIs/capabilities such as `IWL_UCODE_TLV_API_FTM_NEW_RANGE_REQ` and command-version lookup.
- Dependencies: strong coupling to cfg80211 PMSR APIs (`cfg80211_pmsr_report()`, `cfg80211_pmsr_complete()`), mac80211 vif/sta/key state, firmware ABI structs from location-related headers, and internal helpers like `iwl_mvm_send_cmd_status()`, `iwl_mvm_get_sync_time()`, `iwl_mvm_phy_band_from_nl80211()`.
- Integration role: this is the bridge between nl80211/cfg80211 peer measurement requests and Intel firmware ranging commands; it also converts firmware notifications back into cfg80211 PMSR results, preserving per-peer burst indices and optional location elements.
- Risks:
  - Heavy version branching means ABI mismatches are easy if new FW versions alter structure semantics without updating all builder/validator paths.
  - `iwl_mvm_ftm_set_sta()` scans active links and conditionally sets PMF; multi-link or unexpected link-state bugs could silently degrade protected ranging.
  - `iwl_mvm_ftm_lc_notif()` appends location entries without visible deduplication; repeated reports for the same BSSID can accumulate until reset.
  - Old/new API response validation is size-exact; truncated or extended firmware payloads are dropped entirely.
- Study notes: follow the request path in order `iwl_mvm_ftm_start()` -> versioned `*_cmd_*`/`*_put_target_*` -> `iwl_mvm_ftm_send_cmd()`, then response flow `iwl_mvm_ftm_range_resp()` -> `iwl_mvm_ftm_get_lci_civic()` / smoothing / cfg80211 report. The code’s core difficulty is firmware-version compatibility, not ranging math.
