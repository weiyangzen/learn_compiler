# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/scan.h

Source group: `group-002806-3177545d8fc6`
Grouped report: `Docs/researches/groups/group-002806-3177545d8fc6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/scan.h`
- Purpose: scan command/notification ABI for both legacy LMAC scan and newer UMAC scan engines, including direct SSID scans, scheduled/offloaded scan, profile matching, probe-template transport, channel survey, and abort/start/complete notifications.
- Important symbols/config: `struct iwl_scan_req_lmac` is the legacy monolithic request; `struct iwl_scan_req_umac` and later `*_v12/_v17/_v18` split scan into general/channel/periodic/probe parameter blocks; `enum iwl_umac_scan_general_flags*`, `iwl_scan_channel_cfg_umac`, `iwl_scan_probe_req*`, and `iwl_scan_probe_params_v3/v4` carry most feature/version variation; fixed limits like `PROBE_OPTION_MAX`, `SCAN_MAX_NUM_CHANS_V*`, `IWL_MAX_SCHED_SCAN_PLANS`, short-SSID/BSSID array sizes bound the ABI.
- Dependencies/integration: uses `IEEE80211_MAX_SSID_LEN`, `ETH_ALEN`, `BIT()`, `cpu_to_le16()`, and firmware-visible MAC/rate/antenna settings from other headers; these structs are assembled by scan orchestration code and matched to firmware command version.
- Risks: version skew is the main hazard because identical concepts move between unions and standalone parameter structs; units vary by field (`seconds`, `TUs`, microseconds in notifs), and some bits are repurposed (`EXTENDED_DWELL` vs `PROB_REQ_DEFER_SUPP`); tail payloads are variable-sized, so size calculation must follow the exact version’s channel/probe struct.
- Study notes: separate the file into four clusters: offload profile config, LMAC requests, early UMAC union-based requests, and newer UMAC “params block” requests; the comments with `_API_S_VER_*` are the real compatibility map; `general_flags` vs `general_flags_v2` is the key semantic fork for modern scan behavior, especially 6 GHz/OCE/adaptive dwell.
