## `sources/bpf-next/drivers/net/wireless/ath/ath10k/mac.c`

This chunk is the tail of ath10k mac80211/wiphy registration setup plus `ath10k_mac_unregister()`. It configures advertised wireless capabilities based on firmware services, hardware parameters, kernel config, and runtime flags, then registers the device with mac80211 via `ieee80211_register_hw()`.

Important symbols and configuration:
- `ar->hw->wiphy`: main cfg80211 capability surface populated here.
- Firmware service gates via `test_bit(..., ar->wmi.svc_map)`, including NLO, beacon offload, TDLS, RTT responder, TX power per peer, peer TID configs, spoofed/random MAC support, and per-packet software encryption.
- mac80211 feature flags set with `ieee80211_hw_set()`, including aggregation, TDLS features, TX encapsulation offload, and TDLS buffer STA support.
- cfg80211 feature/ext-feature exposure through `wiphy->features`, `wiphy->flags`, and `wiphy_ext_feature_set()`.
- Interface-combination tables selected by `ar->running_fw->fw_file.wmi_op_version`, with special handling for TLV adaptive OCS and 10.4 different beacon interval support.
- `CONFIG_ATH10K_DFS_CERTIFIED` enables DFS detector initialization and teardown.
- `ar->hw_params` controls multicast registration, dynamic SAR, cipher-suite count, raw/hardware checksum behavior, and coverage-class support.

Dependencies and integration role:
- Integrates ath10k hardware/firmware capability discovery into Linux mac80211/cfg80211 registration.
- Depends heavily on WMI service bits and hardware parameter tables to avoid advertising unsupported features.
- Calls regulatory setup through `ath10k_mac_init_rd()` and `ath_regd_init()`.
- Registers with mac80211 only after capability, regulatory, DFS, cipher, queue, and interface-mode setup is complete.
- `ath10k_mac_unregister()` mirrors cleanup: unregister hw, exit DFS detector if present, free allocated 2GHz/5GHz channel arrays, and detach the IEEE80211 device pointer.

Risks and edge cases:
- Incorrect WMI service detection can expose unsupported nl80211/mac80211 capabilities to userspace.
- The cipher-suite count is validated, but invalid values are corrected to `8`, which is a visible fallback worth checking against the actual `cipher_suites` layout elsewhere.
- Error paths must stay aligned with allocation/initialization order; this chunk frees channel arrays and DFS detector state on failure.
- `ar->ops` callbacks are nulled conditionally for unsupported `set_tid_config` and `set_coverage_class`, so callers must tolerate missing ops.
- Interface-combination selection is firmware-version-sensitive; unsupported or unset WMI op versions return `-EINVAL`.

Study notes:
- This is a capability-advertisement hub: compare each advertised flag with the corresponding firmware service bit or hardware parameter.
- Pay close attention to ordering around `ieee80211_register_hw()`: features added after registration, such as AP VLAN software iftypes, may have different visibility semantics than pre-registration fields.
- The unregister path is short and assumes registration-time allocations live in `ar->mac.sbands[...]`; any future allocation added in registration needs matching cleanup on all error labels and unregister.
