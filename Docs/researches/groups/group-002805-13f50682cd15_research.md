## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/location.h`
Defines the firmware-facing ABI for Wi-Fi location/FTM/ToF features: command IDs, request/response payloads, responder configuration, CSI debug transport, and statistics. This is a pure wire-format header with heavy versioning.

- Purpose: models the full location command group, from `TOF_RANGE_REQ_CMD`/`TOF_CONFIG_CMD`/`TOF_RESPONDER_CONFIG_CMD` to notifications like `TOF_RANGE_RESPONSE_NOTIF`, `CSI_CHUNKS_NOTIFICATION`, and `TOF_RESPONDER_STATS`.
- Important symbols: versioned initiator request structs (`iwl_tof_range_req_cmd_v5` through `_v13`, plus current `iwl_tof_range_req_cmd`), per-AP request entries (`iwl_tof_range_req_ap_entry_v2` through current), responder config structs (`iwl_tof_responder_config_cmd_v6` through current), dynamic config structs, status enums (`iwl_tof_entry_status`, `iwl_tof_response_status`), and rate/bandwidth/location-security enums.
- Configuration model: many fields are validity-gated by bitmaps such as `iwl_tof_responder_cmd_valid_field`; feature bits in `iwl_initiator_ap_flags` and `iwl_tof_responder_cfg_flags` select ASAP/non-TB/TB/secure-LTF/PMF/LMR/calibration behavior. Newer versions fold more state into packed fields like `format_bw`, NDP parameter bytes, PN counters, BSS color, band, and timing windows.
- Dependencies: uses Linux types and WLAN constants from `<linux/ieee80211.h>`, `<linux/if_ether.h>`, and `rs.h` for antenna/rate flag masks such as `RATE_MCS_ANT_AB_MSK`. Security-related sizes depend on `IEEE80211_CCMP_PN_LEN`.
- Integration role: this is the contract between driver and firmware for ranging sessions, secure 11az measurements, AP responder mode, and CSI/MCSI diagnostics. Driver code must select the struct version that matches firmware API support and serialize exactly packed little-endian fields.
- Risks/study notes: very high ABI drift risk. Multiple structs share similar names but different layouts; several comments note reused or changed versions, and one comment typo labels v9 responder config as `_VER_8`. Watch duplicated semantic fields across versions (`burst_period`, `beacon_interval`, `bss_color`, NDP params), mixed `u16` vs `__le16`, flexible array payloads, and packed bitfield encodings like `format_bw` and embedded total-LTF positions.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/mac-cfg.h`
Defines the newer MAC/link/station configuration command group for firmware MLD-era APIs: MAC contexts, link contexts, station records, TWT, NAN, channel-switch, and ESR notifications.

- Purpose: enumerates subcommands under `iwl_mac_conf_subcmd_ids` and provides packed payloads for lifecycle/configuration of MACs, links, STAs, AUX STA, ROC, NAN, TWT, session protection, and related notifications.
- Important symbols: `iwl_mac_config_cmd_v3` and current `iwl_mac_config_cmd`, `iwl_link_config_cmd`, `iwl_sta_cfg_cmd_v1`/`v2`/current, `iwl_aux_sta_cmd`, `iwl_remove_sta_cmd`, `iwl_twt_operation_cmd`, `iwl_nan_config_cmd`, and notification structs for missed beacons/VAPs, channel switch start/error, probe-response data, ESR mode/failure.
- Configuration model: uses many explicit modify/feature bitmaps such as `iwl_mac_config_filter_flags`, `iwl_link_ctx_modify_flags`, `iwl_link_ctx_flags`, `iwl_link_ctx_protection_flags`, and per-feature enums for bandwidth, NPCA, station type, ESR reasons, TWT operation, and NAN flags.
- Dependencies: includes `mac.h`, so it reuses `iwl_ac_qos`, `iwl_he_backoff_conf`, `iwl_he_pkt_ext_v2`, `AC_NUM`, and common MAC enums. Also depends on `struct ieee80211_p2p_noa_desc` via the kernel WLAN headers transitively pulled by `mac.h`.
- Integration role: this is the central runtime configuration ABI for multi-link operation. Driver code will create MAC contexts, then link contexts, then station objects, and later push deltas via `modify_mask` or receive link/MAC-specific notifications keyed by `mac_id`, `link_id`, or `id_and_color`.
- Risks/study notes: version layering is dense and field reuse is subtle. `iwl_link_config_cmd` changes meaning by version inside unions and comments mark some fields as removed/repurposed. `link_id` replaces `mac_id` in several notifications, and station config moves from single `link_id` to bitmap `link_mask`; consumers must gate interpretation on firmware command version, not just struct name.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/mac.h`
Older/common MAC-context header with base enums and shared data structures reused by both legacy and newer MAC APIs.

- Purpose: defines shared MAC constants, MAC type/TSF enums, QoS/filter/protection flags, per-role MAC payloads, HE station context payloads, and the older `iwl_mac_ctx_cmd`.
- Important symbols: `iwl_mac_types`, `iwl_tsf_id`, `iwl_mac_data_*` role structs, `iwl_ac_qos`, `iwl_mac_ctx_cmd`, HE packet extension structs `iwl_he_pkt_ext_v1/v2`, HE STA context structs `iwl_he_sta_context_cmd_v1/v2/v3`, and `iwl_he_monitor_cmd`.
- Configuration model: flag enums are split by concern: protection (`iwl_mac_protection_flags`), filter (`iwl_mac_filter_flags`), QoS (`iwl_mac_qos_flags`), client data policy (`iwl_mac_data_policy`), and HE STA capability flags (`iwl_he_sta_ctxt_flags`, `iwl_he_htc_flags`).
- Dependencies: relies on kernel bit macros and types; reused directly by `mac-cfg.h` and `rs.h`. Constants like `IWL_INVALID_STA`, `AC_NUM`, and `MAX_CHANNEL_BW_INDX_API_D_VER_*` are shared ABI building blocks.
- Integration role: provides the baseline shape for MAC-level firmware programming, especially legacy `MAC_CONTEXT_CMD` and HE capability propagation into firmware STA contexts. Newer headers import it instead of redefining these common pieces.
- Risks/study notes: this file mixes legacy single-link constructs and newer HE/EHT extensions. Several fields are version-sensitive (`iwl_he_pkt_ext_v1` vs `v2`, `iwl_he_sta_context_cmd_v3` comment still says `_VER_2`), so study should separate “shared primitive” definitions from obsolete command wrappers.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/nvm-reg.h`
Firmware ABI for NVM access and regulatory management: reading NVM sections, obtaining SKU/regulatory info, MCC updates, TAS, LARI BIOS overrides, PNVM completion, and MCC-to-AP-type tables.

- Purpose: groups regulatory/NVM subcommands and wire structs for persistent config/regulatory state exchange with firmware.
- Important symbols: `iwl_nvm_access_cmd`/`resp`, `iwl_nvm_get_info_rsp_v3` and current `iwl_nvm_get_info_rsp`, `iwl_mcc_update_cmd`, MCC response variants `iwl_mcc_update_resp_v3/v4/v8`, TAS config variants (`iwl_tas_config_cmd_common`, `_v3`, `_v4`, current), LARI config change variants (`_v1`, `_v6`, `_v8`, current), and `iwl_mcc_allowed_ap_type_cmd`.
- Configuration model: enums encode NVM operation/target/section, SKU feature bits, geo info, MCC source/status, TAS UHB permissions, and LARI config masks. BIOS-derived policy is modeled with `iwl_bios_config_hdr` and `bios_value_u32`.
- Dependencies: standalone aside from Linux integer types; imported by `power.h` for BIOS config structs and likely by regulatory code to decode MCC/LAR/TAS state.
- Integration role: this header bridges immutable or semi-static platform data into firmware behavior: NVM sections, country code switching, platform antenna restrictions, and BIOS-originated policy overrides for 6 GHz/11ax/11be/11bn/U-NII features.
- Risks/study notes: command/response version skew is substantial and easy to mishandle because fields widen over time (`cap` grows, channel arrays grow, LARI payloads add bitmaps and BIOS header). Flexible-array responses depend on `n_channels`; driver must bounds-check against version-specific channel counts and not assume `IWL_NUM_CHANNELS_V1`/`V2` interchangeability.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/offload.h`
Tiny header for protocol-offload notifications used around WoWLAN/D3/offloaded beacon capture.

- Purpose: declares offload subcommand IDs and stored-beacon notification payloads.
- Important symbols: `iwl_prot_offload_subcmd_ids`, `iwl_stored_beacon_notif_common`, versioned beacon notifications `iwl_stored_beacon_notif_v2` and current `iwl_stored_beacon_notif`.
- Dependencies: only Linux types/macros via project includes elsewhere; no direct include here because the structs are self-contained.
- Integration role: used when firmware captures a beacon while host is suspended/offloaded. Common timing/rate/channel metadata is paired with raw beacon bytes, and newer versions add `sta_id`.
- Risks/study notes: `byte_count` is the authoritative payload length while `data` is fixed `MAX_STORED_BEACON_SIZE`; consumers must clamp copies and not trust the frame length blindly. Version choice matters because the newer layout inserts `sta_id` before the payload.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/paging.h`
Single-purpose ABI header for firmware paging setup.

- Purpose: defines `iwl_fw_paging_cmd`, which tells firmware where paging blocks live in device-visible memory.
- Important symbols: `NUM_OF_FW_PAGING_BLOCKS` and `iwl_fw_paging_cmd` fields `flags`, `block_size`, `block_num`, `device_phy_addr[]`.
- Dependencies: only fixed-width little-endian types.
- Integration role: part of firmware bootstrap/runtime memory setup rather than WLAN feature control. Driver allocates paging blocks and sends their device physical addresses.
- Risks/study notes: the `device_phy_addr` array is fixed-size for 33 entries even if fewer blocks are active. The comment says “virtual addresses from device side”, so code using DMA/physical terminology should verify exact address-space expectations in callers.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/phy-ctxt.h`
Defines PHY-context configuration ABI: band/channel/width/control-channel encoding and per-context programming structs.

- Purpose: models firmware PHY contexts, including channel geometry, RX-chain control, and later SBB/puncturing fields for wider-band EHT operation.
- Important symbols: band and width macros (`PHY_BAND_*`, `IWL_PHY_CHANNEL_MODE*`), control-position encoding macros, `iwl_fw_channel_info_v1` and current `iwl_fw_channel_info`, `iwl_phy_context_cmd_tail`, `iwl_phy_context_cmd_v1`, and current `iwl_phy_context_cmd`.
- Dependencies: uses little-endian types only; comments reference `enum iwl_ctxt_action` from elsewhere but do not define it here.
- Integration role: driver uses these structs to create/modify PHY contexts tied to bindings/LMACs before MAC/link contexts can operate on a channel. The newer command supports sideband bandwidth and puncture masks for wide-channel operation.
- Risks/study notes: several fields are underdocumented (`txchain_info`, `acquisition_data`, `rxchain_info` comment is `???`). The current struct reuses a union across versions, so parsing must follow firmware API version. Control-channel position encoding is nontrivial and important for 80/160/320 MHz correctness.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/phy.h`
Thermal/PHY operations header centered on DTS temperature sensing, CT-kill, cTDP, temp thresholds, and a few PHY control commands.

- Purpose: enumerates PHY-group subcommands and packed command/notification structs for DTS measurements, cTDP budgeting, CT-kill notifications, temperature threshold reporting, antenna gain/SAR/table commands, and 6 GHz AP TX power constraints.
- Important symbols: `iwl_phy_ops_subcmd_ids`, DTS request/notification structs (`iwl_dts_measurement_cmd`, `iwl_ext_dts_measurement_cmd`, `iwl_dts_measurement_notif*`, `iwl_dts_measurement_resp`), `ct_kill_notif`, `iwl_ctdp_cmd`, `temp_report_ths_cmd`.
- Configuration model: small enums define measurement flags, DTS mode/sensor/bit mode, cTDP operations. Threshold arrays are fixed at `IWL_MAX_DTS_TRIPS`.
- Dependencies: includes `<linux/types.h>` and `<linux/bits.h>` only. Some subcommands named in comments point to structs defined in `power.h`, so this file is part of a broader PHY/power ABI set.
- Integration role: used by thermal and platform-power management paths to query temperature/voltage, react to CT-kill, and set temperature trip points. It is lower-level than link/MAC configuration.
- Risks/study notes: comments mention unioned command choices and external structs not defined locally, so consumers must know the subcommand-to-struct mapping from surrounding code. `ct_kill_notif` intentionally covers two versions in one layout; only v2 uses `dts` and `scheme`.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/power.h`
Large power-management ABI header spanning LTR, legacy/mac/device power tables, TX power restriction commands, SAR/PPAG/geographic power tables, beacon filtering, and 6 GHz AP transmit constraints.

- Purpose: centralizes host-to-firmware power and RF constraint programming, from client PM behavior to per-chain SAR limits and regulatory backoff tables.
- Important symbols: `iwl_ltr_config_cmd_v1` and current `iwl_ltr_config_cmd`, `iwl_powertable_cmd`, `iwl_device_power_cmd`, `iwl_mac_power_cmd`, TX power reduction command families (`iwl_dev_tx_power_cmd_v3_v8`, current `iwl_dev_tx_power_cmd`), geo power profile variants, `iwl_ppag_table_cmd`, `iwl_beacon_filter_cmd`, and `iwl_txpower_constraints_cmd`.
- Configuration model: many feature enums/flags drive selective behavior: `iwl_ltr_config_flags`, `iwl_power_flags`, `iwl_device_power_flags`, `iwl_dev_tx_power_cmd_mode`, geo-table operations, and `iwl_ppag_flags`. Numerous size macros define band/chain/profile matrix dimensions that change by version.
- Dependencies: includes `nvm-reg.h` for BIOS config headers/values reused by geo-power and PPAG/TAS-era commands. This ties RF power policy to the same BIOS-originated metadata model used in regulatory commands.
- Integration role: powers both generic PM state transitions and RF transmit-power governance. Driver code will pick specific struct versions based on firmware API version, often combining per-link/device restrictions with BIOS/regulatory-derived tables.
- Risks/study notes: highest complexity here is version matrix churn. Arrays change dimensionality across versions, and command meaning changes with `set_mode`; the same union carries materially different layouts. Endianness consistency is mostly strict, but some embedded signed power arrays use `__s8`; callers must not apply little-endian conversion there. Macro initializers like `IWL_BF_CMD_CONFIG` are also part of the ABI usage surface.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/rfi.h`
Defines firmware ABI for RF interference mitigation lookup tables.

- Purpose: models an OEM/default frequency-to-channel interference table sent to firmware and a smaller installed-table response/disable notification.
- Important symbols: `iwl_rfi_lut_entry`, `iwl_rfi_config_cmd`, `iwl_rfi_freq_table_status`, `iwl_rfi_freq_table_resp_cmd`, `iwl_rfi_deactivate_notif`.
- Dependencies: only fixed-width types; no external header coupling in this file.
- Integration role: driver can upload a 24-entry LUT, while firmware can report the 4 active installed entries and whether DVFS/feature state blocks use.
- Risks/study notes: table dimensions are fixed and small; status handling matters because `DVFS_NOT_READY` implies retry rather than permanent failure. The deactivate notification carries only a numeric reason, so semantic decoding must live elsewhere.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/rs.h`
Rate-scaling and link-quality ABI plus helper declarations for interpreting `rate_n_flags`.

- Purpose: defines TLC configuration/update/debug commands, the `iwl_lq_cmd` link-quality command, firmware rate index constants, and a large set of bit masks for legacy/v1 and newer v2/v3 `rate_n_flags` encodings.
- Important symbols: TLC config variants (`iwl_tlc_config_cmd_v3/v4/v5/current`), `iwl_tlc_update_notif`, `iwl_dhc_tlc_cmd`, rate-format masks such as `RATE_MCS_MOD_TYPE_*`, `RATE_MCS_CHAN_WIDTH_*`, antenna/STBC/LDPC/BF/GI/LTF bits, `iwl_lq_cmd`, and inline converters `iwl_v3_rate_from_v2_v3` / `iwl_v3_rate_to_v2_v3`.
- Dependencies: includes `mac.h` for `AC_NUM` and related QoS/common wireless definitions, plus Linux bitfield helpers. `location.h` depends on this file for antenna mask constants.
- Integration role: this is shared infrastructure for both configuring firmware TX rate capabilities and decoding/reporting the current rate from firmware notifications. The inline converters bridge firmware generations that encode NSS bits differently.
- Risks/study notes: the rate bitfield section is dense and easy to misuse because there are two incompatible encoding families labeled “version 1” vs “version 2 and 3”. Many masks have similar names with `_V1` and non-`_V1` forms. `LQ_SS_STBC_ALLOWED_MSK` appears to shift by `LQ_SS_STBC_ALLOWED_MSK` instead of `POS`, which is suspicious and worth checking in users or upstream history.
