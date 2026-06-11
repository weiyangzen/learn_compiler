# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/mac-cfg.h

Source group: `group-002805-13f50682cd15`
Grouped report: `Docs/researches/groups/group-002805-13f50682cd15_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/mac-cfg.h`
Defines the newer MAC/link/station configuration command group for firmware MLD-era APIs: MAC contexts, link contexts, station records, TWT, NAN, channel-switch, and ESR notifications.

- Purpose: enumerates subcommands under `iwl_mac_conf_subcmd_ids` and provides packed payloads for lifecycle/configuration of MACs, links, STAs, AUX STA, ROC, NAN, TWT, session protection, and related notifications.
- Important symbols: `iwl_mac_config_cmd_v3` and current `iwl_mac_config_cmd`, `iwl_link_config_cmd`, `iwl_sta_cfg_cmd_v1`/`v2`/current, `iwl_aux_sta_cmd`, `iwl_remove_sta_cmd`, `iwl_twt_operation_cmd`, `iwl_nan_config_cmd`, and notification structs for missed beacons/VAPs, channel switch start/error, probe-response data, ESR mode/failure.
- Configuration model: uses many explicit modify/feature bitmaps such as `iwl_mac_config_filter_flags`, `iwl_link_ctx_modify_flags`, `iwl_link_ctx_flags`, `iwl_link_ctx_protection_flags`, and per-feature enums for bandwidth, NPCA, station type, ESR reasons, TWT operation, and NAN flags.
- Dependencies: includes `mac.h`, so it reuses `iwl_ac_qos`, `iwl_he_backoff_conf`, `iwl_he_pkt_ext_v2`, `AC_NUM`, and common MAC enums. Also depends on `struct ieee80211_p2p_noa_desc` via the kernel WLAN headers transitively pulled by `mac.h`.
- Integration role: this is the central runtime configuration ABI for multi-link operation. Driver code will create MAC contexts, then link contexts, then station objects, and later push deltas via `modify_mask` or receive link/MAC-specific notifications keyed by `mac_id`, `link_id`, or `id_and_color`.
- Risks/study notes: version layering is dense and field reuse is subtle. `iwl_link_config_cmd` changes meaning by version inside unions and comments mark some fields as removed/repurposed. `link_id` replaces `mac_id` in several notifications, and station config moves from single `link_id` to bitmap `link_mask`; consumers must gate interpretation on firmware command version, not just struct name.
