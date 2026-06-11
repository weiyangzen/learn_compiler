# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/ftm-responder.c

Source group: `group-002815-098ca1a23aa8`
Grouped report: `Docs/researches/groups/group-002815-098ca1a23aa8_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/ftm-responder.c`
- Purpose: configures firmware FTM responder mode, dynamic responder LCI/civic/PASN data, and responder-side PASN station cleanup/statistics.
- Important symbols:
  - `iwl_mvm_ftm_start_responder()` drives responder startup from AP `bss_conf`, validates AP mode, refreshes PHY context, sends static config, then optional dynamic config.
  - `iwl_mvm_ftm_responder_cmd()` builds `TOF_RESPONDER_CONFIG_CMD` with version-dependent bandwidth/NDP/band/BSS color fields.
  - Dynamic config paths: `iwl_mvm_ftm_responder_dyn_cfg_v2()` packs aligned IE payloads; `..._v3()` uses embedded buffers plus optional PASN HLTK data.
  - PASN cleanup: `iwl_mvm_resp_del_pasn_sta()`, `iwl_mvm_ftm_responder_clear()`.
  - Stats intake: `iwl_mvm_ftm_responder_stats()` aggregates FW responder stats into `cfg80211_ftm_responder_stats`.
- Configuration points: channel width mapping varies by command version (`set_bw_v1` vs `set_bw_v2`); NDP parameters are enabled from responder config version 8 upward; version 9 adds non-trigger-based timing/BSS color; dynamic config command version 2 vs 3 materially changes payload layout.
- Dependencies: AP-mode `ieee80211_vif`/`ieee80211_bss_conf`, channel context RCU access, internal station allocation/security helpers, firmware command/version discovery, and cfg80211 responder parameter layout.
- Integration role: responder setup sits between AP beacon/channel context state and firmware ranging responder support. It also keeps driver-owned PASN responder state in sync with FW-owned responder station objects.
- Risks:
  - `iwl_mvm_ftm_start_responder()` assumes AP mode with active `ap_ibss_active`; failure modes return generic `-EIO`/`-EINVAL`, so debugging bad caller state may be noisy.
  - Dynamic config size checks are strict; oversized LCI/civic blobs hard-fail with `-ENOBUFS`.
  - Version fallback only recognizes DYN_CONFIG versions 2 and 3; unknown future versions become unsupported immediately.
- Study notes: the key split is “static responder config” vs “dynamic metadata/key config.” Review `iwl_tof_responder_config_cmd*` and `iwl_tof_responder_dyn_config_cmd*` ABI definitions alongside this file.
