# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/mac.h

Source group: `group-002805-13f50682cd15`
Grouped report: `Docs/researches/groups/group-002805-13f50682cd15_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/mac.h`
Older/common MAC-context header with base enums and shared data structures reused by both legacy and newer MAC APIs.

- Purpose: defines shared MAC constants, MAC type/TSF enums, QoS/filter/protection flags, per-role MAC payloads, HE station context payloads, and the older `iwl_mac_ctx_cmd`.
- Important symbols: `iwl_mac_types`, `iwl_tsf_id`, `iwl_mac_data_*` role structs, `iwl_ac_qos`, `iwl_mac_ctx_cmd`, HE packet extension structs `iwl_he_pkt_ext_v1/v2`, HE STA context structs `iwl_he_sta_context_cmd_v1/v2/v3`, and `iwl_he_monitor_cmd`.
- Configuration model: flag enums are split by concern: protection (`iwl_mac_protection_flags`), filter (`iwl_mac_filter_flags`), QoS (`iwl_mac_qos_flags`), client data policy (`iwl_mac_data_policy`), and HE STA capability flags (`iwl_he_sta_ctxt_flags`, `iwl_he_htc_flags`).
- Dependencies: relies on kernel bit macros and types; reused directly by `mac-cfg.h` and `rs.h`. Constants like `IWL_INVALID_STA`, `AC_NUM`, and `MAX_CHANNEL_BW_INDX_API_D_VER_*` are shared ABI building blocks.
- Integration role: provides the baseline shape for MAC-level firmware programming, especially legacy `MAC_CONTEXT_CMD` and HE capability propagation into firmware STA contexts. Newer headers import it instead of redefining these common pieces.
- Risks/study notes: this file mixes legacy single-link constructs and newer HE/EHT extensions. Several fields are version-sensitive (`iwl_he_pkt_ext_v1` vs `v2`, `iwl_he_sta_context_cmd_v3` comment still says `_VER_2`), so study should separate “shared primitive” definitions from obsolete command wrappers.
