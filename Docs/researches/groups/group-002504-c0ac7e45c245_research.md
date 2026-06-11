## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_ptp_hw.c`
Purpose: device-family-specific PTP hardware control for Intel ICE NICs. It programs PHC/source timer state, PHY timer state, timestamp memory, Vernier calibration, CGU pin metadata, and family-specific synchronization flows for E810, E822/E82x, E825/ETH56G, and E830.

Important symbols/configuration:
- Source timer core: `ice_get_ptp_src_clock_index`, `ice_ptp_read_src_incval`, `ice_ptp_src_cmd`, `ice_ptp_exec_tmr_cmd`, `ice_ptp_tmr_cmd`, `ice_ptp_init_time`, `ice_ptp_write_incval`, `ice_ptp_adj_clock`.
- Locking/sync: `ice_ptp_lock`/`ice_ptp_unlock` guard `PFTSYN_SEM`; `ice_ptp_exec_tmr_cmd` also takes `ptp_gltsyn_time_lock`.
- Family dispatch: `hw->mac_type` selects E810, E830, `ICE_MAC_GENERIC` (E82x), or `ICE_MAC_GENERIC_3K_E825` (ETH56G).
- ETH56G path: register/memory address calculators, 40b/64b split-register helpers, PHY time sync (`ice_sync_phy_timer_eth56g`), MAC/PTP config (`ice_phy_cfg_mac_eth56g`, `ice_phy_cfg_ptp_1step_eth56g`), offset math (`ice_ptp_calc_bitslip_eth56g`, `ice_ptp_calc_deskew_eth56g`).
- E82x path: sideband message formatting, Vernier calibration setup (`ice_phy_cfg_uix_e82x`, `ice_phy_cfg_parpcs_e82x`), Tx/Rx offset completion (`ice_phy_cfg_tx_offset_e82x`, `ice_phy_cfg_rx_offset_e82x`), PHY timer lifecycle.
- E810/E830 path: external PHY register/timestamp access, low-latency proxy interface, direct PHC write shortcuts for E830.
- CGU metadata tables: static `ice_cgu_pin_desc` arrays and accessors (`ice_cgu_get_num_pins`, `ice_cgu_get_pin_type`, `ice_get_cgu_state`, `ice_get_cgu_rclk_pin_info`).

Dependencies:
- Hardware register IO and admin/sideband queue helpers: `rd32`, `wr32`, `ice_flush`, `ice_sbq_rw_reg`, AQ/NVM/CGU helpers, `ice_is_primary`, `ice_get_primary_hw`.
- Register definitions and calibration tables from `ice_ptp_hw.h` and `ice_ptp_consts.h`.
- Linux kernel facilities: polling (`read_poll_timeout`), delays, spinlocks, waitqueues, DPLL types.

Integration role:
- This is the low-level timing backend used by higher ICE PTP code. It translates generic timer operations into per-family register sequences and exposes CGU/DPLL pin/state information to synchronization management layers.

Risks:
- Very high hardware-coupling: wrong register pairing, bitfield math, or command ordering can silently desynchronize PHC/PHY timers.
- Timestamp clearing is destructive and must only happen when ready bits are valid; several comments explicitly warn about this.
- Heavy cross-family duplication means fixes must be mirrored carefully between E82x and ETH56G paths.
- Concurrency is delicate around semaphore acquisition, primary-vs-secondary PF access, and E810 low-latency proxy waitqueue state.
- E830 bypasses shadow-command flow for some operations, so common-path assumptions do not always hold.

Study notes:
- Read this as four implementations under one API: source-timer core, E82x, ETH56G, and external-PHY E810/E830.
- The 40-bit timer/register encoding helpers are central; many higher routines are thin wrappers over those primitives.
- The Vernier sections are the most algorithmic part: they convert link-speed/FEC-specific PHY timing into timestamp compensation values.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_ptp_hw.h`
Purpose: public interface and register/constant contract for the ICE PTP hardware layer.

Important symbols/configuration:
- Operation enums: `enum ice_ptp_tmr_cmd`, `enum ice_ptp_link_spd`, `enum ice_ptp_fec_mode`, `enum ice_eth56g_link_spd`, `enum eth56g_res_type`.
- Calibration/config structs: `ice_time_ref_info_e82x`, `ice_vernier_info_e82x`, `ice_eth56g_mac_reg_cfg`, `ice_cgu_pin_desc`, `ice_phy_reg_info_eth56g`.
- Inline helpers tie capabilities to timing constants: `ice_e82x_time_ref`, `ice_set_e82x_time_ref`, `ice_e82x_pll_freq`, `ice_e82x_nominal_incval`, `ice_get_base_incval`.
- Register maps/macros define ABI-like hardware layout for E82x, E810/E830, and ETH56G families.
- Exported API covers timer commands, timestamp retrieval/clearing, PHC init, offset config, representable CGU pin metadata, and interrupt setup.

Dependencies:
- Linux `dpll.h`.
- `struct ice_hw` capabilities fields and many macros/types from the broader ICE driver.
- External constant tables: `eth56g_mac_cfg`, `eth56g_phy_res`, `e82x_time_ref`, `e822_vernier`.

Integration role:
- Shared contract between `ice_ptp_hw.c` and callers. It centralizes family-specific register definitions and exposes only the operations other ICE modules should use.

Risks:
- Header is effectively part of the hardware programming ABI; changing macro values or enum ordering would break register access logic.
- Duplicate `E810C_QSFP_C827_0_HANDLE` / `_1_HANDLE` definitions appear twice, which is harmless if identical but is maintenance debt.
- Many bitfield macros encode non-obvious register layouts; misuse is easy without the companion implementation.

Study notes:
- Use this as the map before reading `ice_ptp_hw.c`.
- The split between E82x and ETH56G is explicit in both enums and register namespaces.
- `ice_get_base_incval` is a good quick summary of family timing models.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_repr.c`
Purpose: port representor lifecycle and netdev operations for VFs and subfunctions in ICE switchdev/eswitch mode.

Important symbols/configuration:
- Stats paths: `ice_repr_inc_tx_stats`, `ice_repr_inc_rx_stats`, `ice_repr_sp_stats64`, `ice_repr_get_stats64`.
- Netdev lifecycle: `ice_repr_vf_open`/`stop`, `ice_repr_sf_open`/`stop`, `ice_repr_reg_netdev`.
- TC offload plumbing: `ice_repr_setup_tc`, `ice_repr_setup_tc_block_cb`, `ice_repr_setup_tc_cls_flower`, `ice_repr_block_cb_list`.
- Creation/removal: `ice_repr_create`, `ice_repr_create_vf`, `ice_repr_create_sf`, `ice_repr_add_vf`, `ice_repr_add_sf`, `ice_repr_rem_vf`, `ice_repr_rem_sf`, `ice_repr_destroy`.
- Discovery/helpers: `ice_netdev_to_repr`, `ice_is_port_repr_netdev`, `ice_repr_get`, `ice_repr_start_tx_queues`, `ice_repr_stop_tx_queues`.

Dependencies:
- ICE eswitch/devlink/SR-IOV/TC/DCB subsystems: `ice_eswitch_*`, `ice_devlink_*`, `ice_vc_notify_vf_link_state`, `ice_add_cls_flower`, `ice_del_cls_flower`.
- Linux netdev APIs, per-CPU stats, flow block callbacks, ethtool hooks.
- `struct ice_repr` from `ice_repr.h`.

Integration role:
- Bridges ICE internal VF/SF objects to Linux representor netdevices, including devlink port exposure and traffic control flower offload hooks.
- VF representors also adjust VF virtual link state and LLDP handling during add/remove/open/stop.

Risks:
- `repr->ops.ready()` is named as readiness but used as an early-return gate in `ice_repr_get_stats64`; the contract reads like “not ready” and is easy to misread.
- Representor add/remove ordering is sensitive: VF path toggles LLDP pass/drop, eswitch VSI config, devlink port creation, and virtchnl ops.
- TC block callback uses a global list head, so block lifecycle correctness depends on surrounding flow block framework behavior.

Study notes:
- VF and SF flows are intentionally parallel, with VF-specific extras for link-state notification and virtchnl/devlink handling.
- Data-plane xmit is delegated entirely through `ice_eswitch_port_start_xmit`; this file mainly handles control-plane wiring and stats.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_repr.h`
Purpose: small interface header for representor objects and helper APIs.

Important symbols/configuration:
- `struct ice_repr_pcpu_stats`: per-CPU packet/byte/drop counters protected by `u64_stats_sync`.
- `enum ice_repr_type`: distinguishes VF vs SF representors.
- `struct ice_repr`: binds source VSI, netdev, metadata destination, bridge port, per-CPU stats, parent MAC, backing VF/SF union, and behavior ops (`add`, `rem`, `ready`).
- Public API: create/destroy/start/stop queue helpers, netdev-to-repr conversion, stats increment helpers, lookup by ID.

Dependencies:
- Linux `dst_metadata.h`.
- ICE core types such as `ice_vsi`, `ice_vf`, `ice_dynamic_port`, `ice_pf`, `ice_esw_br_port`.

Integration role:
- Shared object model between representor management code and other ICE subsystems that need to identify or operate on representors.

Risks:
- The `ops.ready` name is semantically unclear given its use in `ice_repr.c`.
- The VF/SF union assumes callers branch correctly on `type`; misuse would be unsafe.

Study notes:
- This header is intentionally thin; most behavior lives in `ice_repr.c`.
- `id` maps to `src_vsi->vsi_num`, which is the representor lookup key used by `ice_repr_get`.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_sbq_cmd.h`
Purpose: shared firmware/software definition of sideband queue command formats used for PHY/CGU register access.

Important symbols/configuration:
- Opcodes: `enum ice_sbq_opc` with neighbor-device request/event values.
- Wire-format structs: `ice_sbq_cmd_desc`, `ice_sbq_evt_desc`, `ice_sbq_msg_req`, `ice_sbq_msg_cmpl`.
- Device IDs: `ice_sbq_dev_phy_0`, `ice_sbq_dev_cgu`, `ice_sbq_dev_phy_0_peer`, `ice_sbq_dev_cgu_peer`.
- Message operation selection: `ice_sbq_msg_rd`, `ice_sbq_msg_wr`.
- Internal convenience wrapper: `struct ice_sbq_msg_input`.

Dependencies:
- Fixed-width kernel integer and little-endian types.
- Used by PTP and likely other ICE hardware-management paths through `ice_sbq_rw_reg`.

Integration role:
- This is the transport contract for sideband register transactions. `ice_ptp_hw.c` builds `ice_sbq_msg_input` instances, which are then serialized into this firmware-visible format by lower layers.

Risks:
- Layout and endianness are protocol-critical; any field change is effectively a firmware ABI break.
- The header mixes firmware-visible descriptors with a software-only helper struct, so callers must know which is safe to expose on the wire.

Study notes:
- Read this together with the PTP sideband helpers: the PTP code mostly varies `dest_dev`, `opcode`, and split address fields.
- `ice_sbq_msg_input` is the practical entry point for driver code; the descriptor structs explain the underlying transport.
