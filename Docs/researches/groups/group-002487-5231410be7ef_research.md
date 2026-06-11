## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_dcb.c`
- Purpose: core DCB/DCBX implementation for i40e. It parses LLDP MIBs from firmware/NIC into `struct i40e_dcbx_config`, serializes config back into LLDP TLVs, chooses IEEE vs CEE paths based on firmware/MAC version, reads LLDP policy from NVM, and programs several DCB-related hardware registers.
- Important symbols: `i40e_lldp_to_dcb_config`, `i40e_aq_get_dcb_config`, `i40e_get_dcb_config`, `i40e_init_dcb`, `i40e_set_dcb_config`, `i40e_dcb_config_to_lldp`; helpers split by TLV family (`i40e_parse_ieee_*`, `i40e_parse_cee_*`, `i40e_add_ieee_*`); HW programming helpers (`i40e_dcb_hw_*`); NVM readers (`_i40e_read_lldp_cfg`, `i40e_read_lldp_cfg`).
- Dependencies/integration: depends on admin queue and NVM helpers (`i40e_aq_get_lldp_mib`, `i40e_aq_get_cee_dcb_config`, `i40e_aq_set_lldp_mib`, `i40e_read_nvm_module_data`, `i40e_aq_read_nvm`), register accessors `rd32/wr32`, and shared layout/constants from `i40e_dcb.h`. It is the translation layer between firmware LLDP/CEE representations, in-driver config structs, and direct port register programming.
- Risks/study notes: parsing trusts TLV layout heavily; several loops consume `buf[offset + 1/+2]` with minimal malformed-length defense. `i40e_dcb_hw_rx_up2tc_config` ORs new UP→TC fields into `I40E_PRTDCB_RUP2TC` without clearing old mappings first, so stale bits would matter if callers ever rewrite nonzero fields. CEE conversion maps “strict” priorities to `oper_num_tc - 1`, so study callers that provision queues/TC counts to ensure this synthetic mapping stays valid.

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_dcb.h`
- Purpose: shared DCB definitions for TLV formats, DCB status values, packet-buffer sizing math, and public prototypes used by the driver.
- Important symbols/configuration: TLV/OUI/subtype constants for IEEE 802.1Qaz and CEE; packed wire-layout structs (`i40e_lldp_org_tlv`, `i40e_cee_feat_tlv`, `i40e_cee_app_prio`); `struct i40e_rx_pb_config`; `enum i40e_dcb_arbiter_mode`; buffer/watermark macros such as `I40E_STD_DV_TC`.
- Dependencies/integration: includes `i40e_type.h` for core hardware/config types and exports the API surface implemented in `i40e_dcb.c`.
- Risks/study notes: `#pragma pack(1)` is relied on for ABI-exact TLV overlays, so field changes are wire-format sensitive. The math macros are 10G-centric in places (`I40E_PCIRTT_LINK_SPEED_10G`, `I40E_INTERFACE_DELAY_10G_*`), matching comments that other speeds are not fully modeled here.

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_dcb_nl.c`
- Purpose: Linux DCBNL bridge for i40e, exposing IEEE/CEE DCB configuration to userspace and syncing changes into `pf->hw.local_dcbx_config` via `i40e_hw_dcb_config`.
- Important symbols: IEEE ops (`i40e_dcbnl_ieee_getets/getpfc/setets/setpfc/setapp/delapp`), CEE callbacks (`set/get_pg_*`, `set/get_pfc_cfg`, `setall`), capability/mode handlers (`i40e_dcbnl_get_cap`, `i40e_dcbnl_setdcbx`), and app-table utilities (`i40e_dcbnl_set_all`, `i40e_dcbnl_flush_apps`, `i40e_dcbnl_find_app`).
- Dependencies/integration: compiled only under `CONFIG_I40E_DCB`; depends on kernel `dcbnl.h`, user-visible `dcb_ieee_setapp/delapp`, PF/VSI state from `i40e.h`, and the lower-level DCB core in `i40e_dcb.c`.
- Risks/study notes: almost every mutator is gated by `DCB_CAP_DCBX_VER_*` and rejects firmware-managed LLDP (`DCB_CAP_DCBX_LLD_MANAGED`), so DCB mode/state transitions are central to behavior. `ieee_delapp` preserves app slot 0 because firmware requires at least one app; that implicit reservation matters when debugging “cannot delete” behavior.

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_ddp.c`
- Purpose: Dynamic Device Personalization profile management, driven through ethtool flash. It validates package headers, checks whether a profile already exists or overlaps, writes/removes profile data, and tracks rollback-able loads.
- Important symbols: `i40e_ddp_flash`, `i40e_ddp_load`, `i40e_ddp_restore`; profile-list helpers (`i40e_ddp_does_profile_exist`, `i40e_ddp_does_profile_overlap`, `i40e_ddp_profiles_eq/overlap`); firmware bookkeeping helpers (`i40e_add_pinfo`, `i40e_del_pinfo`).
- Dependencies/integration: uses kernel firmware loading (`request_firmware`), adminq DDP operations (`i40e_aq_get_ddp_list`, `i40e_aq_write_ddp`, `i40e_write_profile`, `i40e_rollback_profile`), and package-layout helpers/types from the broader driver.
- Risks/study notes: package validation is intentionally basic: version, total size, segment alignment, and segment offsets, but not segment overlap/content semantics. If profile write succeeds and `i40e_add_pinfo` fails, the code returns error without rolling back the just-written profile. The “old profile” list actually stores the newly loaded package so it can be removed later; it is rollback of the last add, not restoration of a previous unrelated device state.

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_debug.h`
- Purpose: small debug/logging interface: debug-mask enum, forward declaration of `i40e_hw_to_dev`, and convenience macros.
- Important symbols: `enum i40e_debug_mask`, `hw_dbg`, `hw_warn`, `i40e_debug`.
- Dependencies/integration: used by other driver code to gate `dev_info` logging on `hw->debug_mask`.
- Risks/study notes: `i40e_debug(h, m, s, ...)` checks `(h)->debug_mask` but logs with `i40e_hw_to_dev(hw)`, using literal `hw` instead of macro parameter `h`. It works only when the caller’s variable is actually named `hw`; that is a brittle macro bug.

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_debugfs.c`
- Purpose: debugfs control surface for privileged runtime inspection and ad hoc operations: VSI/VEB/VF dumps, descriptor/AQ dumps, LLDP control, NVM reads, register read/write, resets, and some netdev op triggers.
- Important symbols: top-level handlers `i40e_dbg_command_write` and `i40e_dbg_netdev_ops_write`; setup/teardown `i40e_dbg_init/exit`, `i40e_dbg_pf_init/exit`; many dump helpers like `i40e_dbg_dump_vsi_seid`, `i40e_dbg_dump_desc`, `i40e_dbg_dump_aq_desc`.
- Dependencies/integration: compiled only under `CONFIG_DEBUG_FS`; depends broadly on PF/VSI/VEB/VF internals, adminq helpers, debugfs/file APIs, and some DCB/LLDP behavior under `CONFIG_I40E_DCB`.
- Risks/study notes: this is a powerful maintenance backdoor, not a stable ABI. It exposes raw register writes, arbitrary AQ commands, LLDP start/stop, and NVM reads, so misuse can perturb device state significantly. Many dumps are best-effort snapshots over live structures; concurrency protection is limited and geared toward debugging rather than strict consistency.

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_devids.h`
- Purpose: PCI device ID catalog for supported i40e adapters.
- Important symbols: `I40E_DEV_ID_*` constants for XL710/X710/X722 families and helper macro `I40E_IS_X710TL_DEVICE(d)`.
- Dependencies/integration: included wherever probe-time device identification or feature branching needs numeric device IDs.
- Risks/study notes: pure configuration/header data; changes here affect probe/support matrix and any device-specific conditionals keyed on these IDs.

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_devlink.c`
- Purpose: devlink integration for PF allocation/lifetime, info reporting, one runtime parameter, and physical port registration.
- Important symbols: parameter handlers `i40e_max_mac_per_vf_get/set`; devlink info helpers for DSN/FW/NVM/PBA strings; lifecycle/API functions `i40e_alloc_pf`, `i40e_free_pf`, `i40e_devlink_register/unregister`, `i40e_devlink_create_port/destroy_port`.
- Dependencies/integration: built on `net/devlink.h`, PCI DSN access, and existing firmware/NVM version helpers such as `i40e_info_nvm_ver`, `i40e_info_eetrack`, `i40e_info_civd_ver`. `i40e_alloc_pf` makes devlink own the `struct i40e_pf` storage.
- Risks/study notes: `max_mac_per_vf` is mutable only when SR-IOV is disabled, enforced in the setter. `i40e_devlink_register` logs parameter-registration failure but still calls `devlink_register`, so partial devlink functionality is possible.

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_devlink.h`
- Purpose: small header exporting the devlink/PF allocation and registration API.
- Important symbols: declarations for `i40e_alloc_pf`, `i40e_free_pf`, `i40e_devlink_register/unregister`, `i40e_devlink_create_port/destroy_port`.
- Dependencies/integration: included by driver code that manages PF object lifetime and devlink hookup.
- Risks/study notes: minimal interface header; the important architectural point is that PF allocation is tied to `devlink_alloc`, not plain `kzalloc`.

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_diag.c`
- Purpose: low-level diagnostics for register pattern testing and EEPROM/NVM checksum validation.
- Important symbols: `i40e_diag_reg_pattern_test`, exported `i40e_reg_list[]`, `i40e_diag_reg_test`, `i40e_diag_eeprom_test`.
- Dependencies/integration: uses `rd32/wr32`, debug logging via `i40e_debug`, and NVM helpers `i40e_read_nvm_word` / `i40e_validate_nvm_checksum`. `i40e_reg_list` encodes per-register masks, element counts, and strides.
- Risks/study notes: register tests save/restore original register values, but they still actively write hardware registers and therefore assume the chosen masks are safe in the current context. Dynamic resource sizing uses `hw->func_caps.num_tx_qp` and `num_msix_vectors`; reading failures there could change test coverage.

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_diag.h`
- Purpose: public declarations for the diagnostics module.
- Important symbols: `enum i40e_lb_mode`, `struct i40e_diag_reg_test_info`, extern `i40e_reg_list[]`, and prototypes for `i40e_diag_reg_test` / `i40e_diag_eeprom_test`.
- Dependencies/integration: includes `i40e_adminq_cmd.h` for loopback mode constants and forward-declares `struct i40e_hw`.
- Risks/study notes: this header is thin; the main thing to track is that `enum i40e_lb_mode` values are wired directly to adminq loopback constants, so it is effectively an ABI shim between diagnostics/control code and firmware command definitions.
