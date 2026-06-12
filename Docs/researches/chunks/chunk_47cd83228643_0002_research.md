# Chunk Research: chunk_47cd83228643_0002

Source path: `sources/linux/drivers/net/wireless/ath/ath10k/mac.c`
Line range: 10096-10380

## Scope

This chunk covers the final portion of `ath10k_mac_register(struct ath10k *ar)` and all of `ath10k_mac_unregister(struct ath10k *ar)`. The code configures the mac80211/cfg80211-visible hardware and wiphy capability surface after the earlier chunk has already allocated supported-band channel arrays, installed base interface modes, and set many `ieee80211_hw` flags.

The chunk then performs late registration-time setup: WoW capability initialization, advertised extended features, TID configuration support, queue counts, firmware-version-specific interface combinations, SAR support, DFS detector setup, regulatory initialization, cipher-suite publication, `ieee80211_register_hw()`, optional regulatory hints, and cleanup labels. The unregister function mirrors the successful registration cleanup path by unregistering mac80211, tearing down DFS detection, freeing duplicated channel arrays, and clearing the device pointer.

## APIs And Entry Points

- `ath10k_mac_register(struct ath10k *ar)` is an exported driver-internal registration entry declared in `mac.h`. In this line range it mutates `ar->hw`, `ar->hw->wiphy`, `ar->ops`, `ar->dfs_detector`, and `ar->ath_common.regulatory`, returns `0` on success, or returns a negative error code from one of the late setup stages.
- `ath10k_mac_unregister(struct ath10k *ar)` is the matching teardown entry point declared in `mac.h`. It has no return value and assumes the successful-registration resources exist or are safely nullable.
- The code calls mac80211/cfg80211 APIs and helpers: `ieee80211_hw_set()`, `wiphy_ext_feature_set()`, `ieee80211_register_hw()`, `ieee80211_unregister_hw()`, `regulatory_hint()`, `ath_regd_init()`, `ath_is_world_regd()`, and `SET_IEEE80211_DEV()`.
- The code calls ath10k-local helpers and hooks: `ath10k_wow_init()`, `ath10k_peer_stats_enabled()`, `ath10k_mac_init_rd()`, `ath10k_reg_notifier`, `ath10k_warn()`, and `ath10k_err()`.
- DFS setup is conditional on `CONFIG_ATH10K_DFS_CERTIFIED` through `IS_ENABLED()`, using `dfs_pattern_detector_init()` and the returned detector's `exit` method.

## Capability Advertisement

- Lines 10097-10103 advertise SMPS and aggregation behavior from firmware HT capability bits. `WMI_HT_CAP_DYNAMIC_SMPS` adds `NL80211_FEATURE_DYNAMIC_SMPS`; `WMI_HT_CAP_ENABLED` enables `AMPDU_AGGREGATION` and `TX_AMPDU_SETUP_IN_HW`.
- Lines 10105-10117 set scan limits and, if firmware advertises `WMI_SERVICE_NLO`, scheduled-scan limits and `NL80211_FEATURE_ND_RANDOM_MAC_ADDR`.
- Lines 10120-10124 set mac80211 private data sizes for VIF, station, and TXQ objects, plus the hardware maximum listen interval.
- Lines 10126-10137 advertise AP probe-response offload when `WMI_SERVICE_BEACON_OFFLOAD` exists. The comment is important: firmware still delivers WPS/P2P probe requests to userspace so responses can be generated correctly, so the offload flags are partly an advertised compatibility behavior rather than a full autonomous firmware response path.
- Lines 10139-10147 advertise TDLS flags and TDLS buffer-station support based on `WMI_SERVICE_TDLS`, `WMI_SERVICE_TDLS_EXPLICIT_MODE_ONLY`, `WMI_SERVICE_TDLS_WIDER_BANDWIDTH`, and `WMI_SERVICE_TDLS_UAPSD_BUFFER_STA`.
- Lines 10149-10153 advertise TX encapsulation offload only when global `ath10k_frame_mode` is Ethernet and the WMI vdev `tx_encap_type` parameter is supported.
- Lines 10155-10163 advertise remain-on-channel, channel switch, AP UAPSD, AP mode channel-width change, AP scan, and the maximum AP associated station count from `ar->max_num_stations`.
- Lines 10171-10196 set cfg80211 extended features: VHT IBSS, configurable scan dwell, AQL, optional multicast registrations, ACK signal support, airtime fairness, FTM responder role, and per-station TX power support.
- Lines 10198-10218 publish peer/TID configuration support if firmware advertises `WMI_SERVICE_PEER_TID_CONFIGS_SUPPORT`. VIF-level support includes NOACK, short/long retry, AMPDU control, TX rate, and TX rate type; `WMI_SERVICE_EXT_PEER_TID_CONFIGS_SUPPORT` additionally enables RTS/CTS control. Peer-level support mirrors VIF support. If unsupported, the driver nulls `ar->ops->set_tid_config`, removing the mac80211 operation.
- Lines 10223-10229 set `ar->hw->queues` to `IEEE80211_MAX_QUEUES` and reserve the final queue as the offchannel TX hardware queue. The comment ties this to ath10k's use of vdev IDs as queue numbers and avoids accidental queue stopping on a normal vdev ID.
- Lines 10277-10281 advertise SAR capabilities when `ar->hw_params.dynamic_sar_support` is true and publish `NETIF_F_HW_CSUM` when the driver is not in raw mode.
- Lines 10310-10313 add scan random-MAC support when `WMI_SERVICE_SPOOF_MAC_SUPPORT` is present.
- Lines 10315-10327 publish the local `cipher_suites` array from the earlier part of `ath10k_mac_register()` and set `n_cipher_suites` from chip-specific `ar->hw_params.n_cipher_suites`, with a defensive fallback to `8` if the value is zero or exceeds the array length.
- Lines 10329-10331 advertise CQM RSSI list support and set the airtime weight multiplier.
- Lines 10339-10342 add AP VLAN interface support to both `interface_modes` and `software_iftypes` only when firmware supports per-packet software encryption.

## Firmware Version And Interface Combinations

Lines 10231-10275 choose `wiphy->iface_combinations` from static tables defined earlier in this file, keyed by `ar->running_fw->fw_file.wmi_op_version`.

- `ATH10K_FW_WMI_OP_VERSION_MAIN` uses `ath10k_if_comb`, sets its count, and enables IBSS interface mode.
- `ATH10K_FW_WMI_OP_VERSION_TLV` uses `ath10k_tlv_qcs_if_comb` when `WMI_SERVICE_ADAPTIVE_OCS` is present, otherwise `ath10k_tlv_if_comb`, then enables IBSS.
- `ATH10K_FW_WMI_OP_VERSION_10_1`, `10_2`, and `10_2_4` use `ath10k_10x_if_comb`.
- `ATH10K_FW_WMI_OP_VERSION_10_4` uses `ath10k_10_4_if_comb`, but switches to `ath10k_10_4_bcn_int_if_comb` if firmware supports different beacon intervals.
- `ATH10K_FW_WMI_OP_VERSION_UNSET` and `ATH10K_FW_WMI_OP_VERSION_MAX` trigger `WARN_ON(1)`, set `ret = -EINVAL`, and jump to `err_free`.

The actual limits, channel-count allowances, beacon interval constraints, and DFS radar-width fields in these combination tables are outside this chunk.

## Registration And Regulatory Flow

The high-level in-range control flow is linear capability setup followed by staged registration with unwind labels:

1. Populate wiphy and hardware capability fields from firmware feature/service maps, hardware params, global frame mode, and driver flags.
2. Call `ath10k_wow_init(ar)`. On failure, log a warning and jump to `err_free`.
3. Select interface combination tables. Unsupported/invalid WMI op versions abort through `err_free`.
4. Optionally initialize DFS pattern detection before regulatory derivation. Failure to allocate a detector is logged but is not fatal.
5. Call `ath10k_mac_init_rd(ar)`. On failure, log an error and jump to `err_dfs_detector_exit`. The helper is defined immediately before `ath10k_mac_register()` and currently always returns `0`, but it may fall back from ACPI WRDD to EEPROM regulatory data.
6. Disable `ar->ops->set_coverage_class` if the chipset hook `ar->hw_params.hw_ops->set_coverage_class` is absent.
7. Call `ath_regd_init(&ar->ath_common.regulatory, ar->hw->wiphy, ath10k_reg_notifier)`. On failure, log and jump to `err_dfs_detector_exit`.
8. Publish cipher suites, CQM RSSI list support, and airtime weight multiplier.
9. Call `ieee80211_register_hw(ar->hw)`. On failure, log and jump to `err_dfs_detector_exit`.
10. After successful mac80211 registration, optionally add AP VLAN software interface support.
11. If both `reg_world_copy` and current regulatory domains are non-world domains, call `regulatory_hint()` with `ar->ath_common.regulatory.alpha2`; on failure jump to `err_unregister`.
12. Return `0` on success.

The unwind labels are ordered from most-registered to least-registered state:

- `err_unregister` calls `ieee80211_unregister_hw(ar->hw)` and falls through.
- `err_dfs_detector_exit` calls `ar->dfs_detector->exit(ar->dfs_detector)` if DFS support is compiled in and a detector exists, then falls through.
- `err_free` frees both 2 GHz and 5 GHz channel arrays, clears the ieee80211 device association with `SET_IEEE80211_DEV(ar->hw, NULL)`, and returns `ret`.

## State And Data Effects

- `ar->hw->wiphy->features`, `flags`, `ext_features`, `interface_modes`, `software_iftypes`, scan/scheduled-scan limits, probe-response offload flags, TID config support, SAR capability pointer, cipher-suite pointer/count, and interface-combination pointer/count are modified.
- `ar->hw` fields modified include `vif_data_size`, `sta_data_size`, `txq_data_size`, `max_listen_interval`, `queues`, `offchannel_tx_hw_queue`, `netdev_features`, and `weight_multiplier`.
- `ar->ops->set_tid_config` and `ar->ops->set_coverage_class` may be set to `NULL` to suppress unsupported operations before the ops table is visible through registration.
- `ar->dfs_detector` may be assigned a pattern detector object when DFS certification support is built in. Its lifetime is tied to register failure cleanup or `ath10k_mac_unregister()`.
- `ar->ath_common.debug_mask` is overwritten with `ATH_DBG_DFS` before DFS detector initialization under `CONFIG_ATH10K_DFS_CERTIFIED`.
- `ar->ath_common.regulatory.current_rd` is set by the preceding helper `ath10k_mac_init_rd()` and is then used by `ath_regd_init()` and later non-world regulatory-hint logic.
- The channel arrays allocated earlier in `ath10k_mac_register()` remain owned by `ar->mac.sbands[*].channels`; this chunk frees them on registration failure and unregister.

## Dependencies

- Firmware and service discovery must have populated `ar->running_fw`, `ar->normal_mode_fw`, `ar->wmi.svc_map`, `ar->wmi.vdev_param`, `ar->ht_cap_info`, and `ar->vht_cap_info` before this function reaches these lines.
- Hardware parameter tables in `ar->hw_params` provide feature toggles such as multicast frame registration, dynamic SAR support, cipher-suite count, CCK rate map behavior from the earlier chunk, and `hw_ops->set_coverage_class`.
- Static interface-combination arrays and SAR capability data are defined earlier in `mac.c`.
- The static `cipher_suites` array is declared at the top of `ath10k_mac_register()` outside this chunk, so lines 10315-10327 depend on cross-range state within the same function.
- cfg80211/mac80211 structures and constants define the advertised ABI seen by userspace through nl80211 and by mac80211 through `struct ieee80211_hw`.
- Regulatory behavior depends on ath common regulatory helpers, ACPI WRDD parsing in nearby preceding code, EEPROM regulatory data, and cfg80211 regulatory core state.
- Callers in `core.c` invoke `ath10k_mac_register()` during probe after firmware probing and invoke `ath10k_mac_unregister()` during unregister paths.

## Risks And Failure Modes

- Capability over-advertisement is the main behavioral risk. Many feature bits are derived from firmware service flags; if firmware reports support imprecisely, userspace/mac80211 may attempt unsupported TDLS, scan, TID config, TX encapsulation, FTM, AP VLAN, or regulatory operations.
- `ar->ops` is mutated in place before registration. If the ops table is shared unexpectedly across devices rather than per-device copied, nulling `set_tid_config` or `set_coverage_class` could affect other radios. The surrounding allocation of `ar->ops` is outside this chunk and must confirm ownership.
- `ath10k_wow_init()` failure aborts early through `err_free`, but `ath10k_wow_init()` internals are outside this chunk. Any partially initialized WoW state on failure must be cleaned by that helper or by broader teardown.
- DFS detector allocation failure is non-fatal. That is intentional in the visible code but means the driver may continue registered without DFS pattern detection even when `CONFIG_ATH10K_DFS_CERTIFIED` is enabled.
- The code overwrites `ar->ath_common.debug_mask` with `ATH_DBG_DFS` under DFS-certified builds. If other debug mask state was configured earlier, this assignment may discard it.
- The cipher-suite fallback mutates `ar->hw_params.n_cipher_suites` to `8` after logging an invalid value. This keeps registration alive but may hide a bad hardware table entry behind a conservative capability set.
- `regulatory_hint()` happens after `ieee80211_register_hw()`. If the hint fails, the code unregisters hw and releases resources; consumers must not assume partial successful registration remains available.
- Both error cleanup and unregister call `kfree()` on channel pointers but do not null them. This is safe for a single cleanup path, but a double call to `ath10k_mac_unregister()` or mixed failure/manual cleanup would risk double-free if higher-level state management allowed it.
- The AP VLAN interface mode is added after `ieee80211_register_hw()`. If mac80211/cfg80211 expects interface-mode advertisement to be finalized before registration, this ordering is worth validating against the framework's registration semantics.

## Unresolved Cross-Chunk References

- Lines before 10096 contain the start of `ath10k_mac_register()`, including MAC address handling, channel-array allocation, band setup, HT/VHT capability setup, base interface modes, and the local `cipher_suites` array.
- `ath10k_wow_init()` is implemented in `wow.c` or stubbed from `wow.h` depending on build configuration; its allocation and failure semantics are outside this chunk.
- Static interface-combination tables selected in lines 10231-10269 are defined earlier around lines 9667-9821 and should be merged with this report for exact concurrency/channel limits.
- `ath10k_mac_init_rd()` and its ACPI WRDD helper are just before this function and determine how `current_rd` is selected before regulatory init.
- `ath10k_reg_notifier` is referenced as a callback but defined elsewhere in `mac.c`; its side effects on regulatory changes are not visible here.
- The ownership and mutability of `ar->ops` and `ar->hw_params.hw_ops` are defined outside this chunk.
- Higher-level probe/unregister sequencing in `core.c` determines whether `ath10k_mac_unregister()` can be called only after successful `ath10k_mac_register()` and whether double cleanup is structurally impossible.
