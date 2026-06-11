## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_base.c`
Purpose: queue/ring lifecycle code for the ICE driver’s VSI datapath. It allocates PF queue IDs to VSIs, builds Rx/Tx queue contexts, attaches rings to interrupt vectors/NAPI, programs queue interrupts, and implements per-queue enable/disable flows used by bring-up, rebuild, XDP, and reset paths.

Important symbols/configuration:
- Queue assignment: `__ice_vsi_get_qs_contig`, `__ice_vsi_get_qs_sc`, `__ice_vsi_get_qs` allocate PF queue IDs via bitmaps under `qs_mutex`, preferring contiguous ranges and falling back to scatter mode.
- Interrupt/vector setup: `ice_vsi_alloc_q_vector`, `ice_free_q_vector`, `ice_vsi_alloc_q_vectors`, `ice_vsi_map_rings_to_vectors`, `ice_cfg_itr`, `ice_cfg_txq_interrupt`, `ice_cfg_rxq_interrupt`, `ice_trigger_sw_intr`.
- Rx programming: `ice_setup_rx_ctx` fills `struct ice_rlan_ctx` and writes it with `ice_write_rxq_ctx`; `ice_vsi_cfg_rxq` also integrates AF_XDP/XSK registration and page-pool/libeth fast-queue creation via `ice_rxq_pp_create`.
- Tx programming: `ice_setup_tx_ctx`, `ice_setup_txtime_ctx`, `ice_vsi_cfg_txq`, `ice_cfg_tstamp`; `ice_set_txq_ctx_vmvf` selects PF/VF/VMQ identity fields for hardware context.
- Queue pair control: `ice_qp_dis` and `ice_qp_ena` are high-level stop/start sequences coordinating NAPI, interrupts, Tx disable AQ calls, Rx enable bits, ring cleanup, XDP queue state, and netdev queue state.
- Timing-sensitive hardware waits: `ice_pf_rxq_wait`, `ice_vsi_ctrl_one_rx_ring`, `ice_vsi_wait_one_rx_ring`.

Dependencies:
- Uses queue-context writers and AQ helpers from `ice_common.c`/`ice_common.h`, notably `ice_write_rxq_ctx`, `ice_ena_vsi_txq`, `ice_dis_vsi_txq`, `ice_aq_set_txtimeq`.
- Depends on many driver-local helpers/types from `ice_lib.h`, `ice_dcb_lib.h`, `ice_sriov.h`, and XDP/libeth APIs from `<net/xdp_sock_drv.h>` and `<linux/net/intel/libie/rx.h>`.
- Hardware interaction is register-heavy: `QRX_CTRL`, `QINT_*`, `GLINT_*`, `QTX_COMM_DBELL`, `QRX_TAIL`, E830 Tx-time registers.

Integration role:
- This is the datapath bridge between per-VSI software objects (`ice_vsi`, `ice_tx_ring`, `ice_rx_ring`, `ice_q_vector`) and firmware/hardware queue state.
- It is the layer that turns scheduler/queue allocations into programmed contexts and interrupt mappings.
- XDP/AF_XDP support is not a side path here; it is wired directly into normal Rx/Tx queue bring-up.

Risks:
- `__ice_vsi_get_qs_sc` rollback clears `qs_cfg->vsi_map[index]` rather than `index + vsi_map_offset`; if caller uses a nonzero offset, rollback bookkeeping is easy to reason about incorrectly.
- `ice_calc_ts_ring_count` loops `i < ICE_TXTIME_FETCH_PROFILE_CNT` but reads `E830_GLTXTIME_FETCH_PROFILE(prof, 0)` without using `i`; visible code suggests repeated reads of one profile rather than scanning profiles.
- Many paths mix software state mutation and hardware/AQ programming; partial failure can leave partially configured vectors/queues and relies on callers or later teardown to recover.
- `ice_qp_dis` ignores the return from `ice_vsi_ctrl_one_rx_ring(..., false, ..., false)` and does not wait for Rx disable completion before cleaning rings.

Study notes:
- Follow one queue-pair lifecycle end-to-end: `ice_qp_ena` -> `ice_vsi_cfg_single_txq`/`ice_vsi_cfg_single_rxq` -> interrupt setup -> Rx enable -> NAPI/IRQ enable.
- Contrast PF/VF/CTRL/LB handling in `ice_vsi_alloc_q_vector`, `ice_setup_rx_ctx`, and `ice_set_txq_ctx_vmvf`; VSI type materially changes IRQ sharing and descriptor semantics.
- XDP integration points are concentrated in `ice_vsi_cfg_rxq`, `ice_vsi_cfg_xdp_txqs`, `ice_cfg_txq_interrupt`, and `ice_qp_ena`.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_base.h`
Purpose: public interface for the queue/ring/VSI datapath helpers implemented in `ice_base.c`.

Important symbols/configuration:
- Exported Rx/Tx bring-up APIs: `ice_vsi_cfg_single_rxq`, `ice_vsi_cfg_rxqs`, `ice_vsi_cfg_single_txq`, `ice_vsi_cfg_lan_txqs`, `ice_vsi_cfg_xdp_txqs`.
- Queue allocation/control APIs: `__ice_vsi_get_qs`, `ice_vsi_ctrl_one_rx_ring`, `ice_vsi_wait_one_rx_ring`, `ice_vsi_stop_tx_ring`, `ice_fill_txq_meta`, `ice_qp_ena`, `ice_qp_dis`.
- Interrupt/vector APIs: `ice_vsi_alloc_q_vectors`, `ice_vsi_map_rings_to_vectors`, `ice_vsi_free_q_vectors`, `ice_cfg_itr`, `ice_cfg_txq_interrupt`, `ice_cfg_rxq_interrupt`, `ice_trigger_sw_intr`.
- Timestamp helper: `ice_calc_ts_ring_count`.

Dependencies:
- Includes only `ice.h`; this header is a thin declaration surface over core driver types like `ice_vsi`, `ice_hw`, `ice_tx_ring`, `ice_q_vector`, `ice_txq_meta`.

Integration role:
- Defines the contract other ICE modules use to create, map, program, enable, disable, and tear down queues and interrupt vectors.

Risks:
- The header exposes a broad lifecycle surface without documenting call ordering; correctness depends on callers already knowing the expected sequencing.
- `__ice_vsi_get_qs` remains externally visible despite being an internal-style helper by naming convention.

Study notes:
- Read this header as the minimal index for queue-management entry points; then map each declaration to the concrete sequencing in `ice_base.c`.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_common.c`
Purpose: core hardware/firmware support layer for the ICE driver. It handles device initialization/reset, Admin Queue and Sideband Queue command wrappers, capability discovery, PHY/link management, scheduler queue AQ plumbing, queue-context pack/unpack and HW access, replay after reset, and several low-level telemetry/configuration helpers.

Important symbols/configuration:
- Hardware init/reset: `ice_init_hw`, `ice_deinit_hw`, `ice_check_reset`, `ice_pf_reset`, `ice_reset`, `ice_wait_fw_load`, `ice_set_mac_type`, `ice_get_itr_intrl_gran`.
- Queue context serialization: packed-field tables `ice_rlan_ctx_fields`, `ice_tlan_ctx_fields`, `ice_txtime_ctx_fields`; helpers `ice_pack_rxq_ctx`, `ice_write_rxq_ctx`, `ice_read_rxq_ctx`, `ice_pack_txq_ctx`, `ice_write_txq_ctx`, `ice_read_txq_ctx`, `ice_pack_txtime_ctx`.
- Admin Queue transport: `ice_aq_send_cmd` wraps `ice_sq_send_cmd_retry` and gates most opcodes behind the global config software mutex `ice_global_cfg_lock_sw`; retry policy is opcode-specific in `ice_should_retry_sq_send_cmd`.
- Capability parsing: `ice_aq_list_caps`, `ice_discover_dev_caps`, `ice_discover_func_caps`, `ice_parse_common_caps`, `ice_parse_func_caps`, `ice_parse_dev_caps`, `ice_set_safe_mode_caps`.
- PHY/link handling: `ice_aq_get_phy_caps`, `ice_aq_get_link_info`, `ice_get_media_type`, `ice_get_link_speed_based_on_phy_type`, `ice_update_phy_type`, `ice_aq_set_phy_cfg`, `ice_set_fc`, `ice_cfg_phy_fec`, `ice_update_link_info`.
- Scheduler/queue AQ flows: `ice_ena_vsi_txq`, `ice_dis_vsi_txq`, `ice_cfg_vsi_lan`, `ice_cfg_vsi_rdma`, `ice_ena_vsi_rdma_qset`, `ice_dis_vsi_rdma_qset`, plus raw AQ builders `ice_aq_add_lan_txq`, `ice_aq_dis_lan_txq`, `ice_aq_add_rdma_qsets`, `ice_aq_cfg_lan_txq`, `ice_aq_set_txtimeq`.
- Replay/state restore: `ice_replay_pre_init`, `ice_replay_vsi`, `ice_replay_post`.
- Register/SBQ utilities: `ice_sbq_rw_reg`, CGU read/write helpers, FEC stats, I2C, GPIO, SFF EEPROM, sensor reads.

Dependencies:
- Includes scheduler, AQ command, flow, PTP, packing, switch/filter headers and uses kernel helpers like `pack_fields`, `unpack_fields`, `devm_kzalloc`, `xa_init_flags`, locking, list APIs.
- Strongly coupled to firmware ABI structures such as `libie_aq_desc`, numerous `ice_aqc_*` command payloads, and device registers/macros (`GLNVM_ULD`, `GLCOMM_QTX_CNTX_*`, `QRX_CONTEXT`, etc.).
- Called by datapath code in `ice_base.c` for context programming and AQ queue operations.

Integration role:
- This file is the hardware abstraction/control plane backbone of the driver.
- It converts driver structs into firmware command payloads and bit-packed queue contexts, maintains capability state in `ice_hw`, and synchronizes software scheduler/filter state with hardware across initialization and reset.
- It is also the primary compatibility layer across MAC families (`E810`, generic E82x/E823, E825, E830).

Risks:
- Reset and AQ paths are stateful and timing-sensitive; many routines depend on register polls, FW completion bits, and precise opcode allowlists during global config lock windows.
- `ice_aq_manage_mac_read` inspects flags from `cmd` after `ice_aq_send_cmd`; correctness depends on the AQ descriptor response overlay behavior of `libie_aq_desc`.
- Queue-context HW access serializes Tx context reads/writes with `adapter->txq_ctx_lock`; misuse elsewhere would create cross-PF races on shared context registers.
- Capability parsing silently ignores unknown caps except debug logs, so new FW capability records may be functionally invisible until explicit support is added.
- `ice_get_media_type` treats simultaneous `phy_type_low` and `phy_type_high` as unknown; callers must tolerate ambiguity rather than assume a single resolved medium.

Study notes:
- Start with `ice_init_hw`; it gives the high-level dependency order: reset -> control queues -> capabilities -> switch/scheduler -> PHY/link -> MAC -> tables -> FW wait.
- The packed-field arrays are the ABI-critical part for queue contexts; they deserve careful comparison against hardware documentation because bit positions are explicit here.
- For queue enable/disable behavior, pair this file with `ice_base.c`: this file builds/sends AQ requests, while `ice_base.c` decides when to call them.
- The global-config-lock logic in `ice_aq_send_cmd` is central to understanding which firmware commands may legally run during package download/update flows.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_common.h`
Purpose: declaration header for the ICE hardware/common control layer, plus a small set of hardware register/bitfield definitions related to FEC and CGU access.

Important symbols/configuration:
- Constants for FEC sideband access: `FEC_CORR_*`, `FEC_UNCORR_*`, `FEC_RECEIVER_ID_*`.
- CGU register/field definitions: `ICE_CGU_R9`, `ICE_CGU_R16`, `ICE_CGU_R19`, `ICE_CGU_R22`, `ICE_CGU_R23`, `ICE_CGU_R24`, `ICE_CGU_*` bit masks.
- Exported lifecycle APIs: `ice_init_hw`, `ice_deinit_hw`, `ice_reset`, `ice_get_caps`, `ice_clear_pxe_mode`.
- Exported AQ/SBQ interfaces: `ice_aq_send_cmd`, `ice_sq_send_cmd`, `ice_sbq_rw_reg`, many PHY/link/CGU/GPIO/I2C/RSS helpers, queue scheduler APIs, replay APIs, and queue-context read/write helpers.
- Exposes global serialization primitive `extern struct mutex ice_global_cfg_lock_sw`.

Dependencies:
- Pulls in the major ICE type/config headers: `ice.h`, `ice_type.h`, `ice_nvm.h`, `ice_flex_pipe.h`, `ice_parser.h`, `ice_switch.h`, `ice_fdir.h`, plus `virtchnl` and Linux bitfield helpers.

Integration role:
- Serves as the central hardware-control API surface for the rest of the driver.
- Encodes which `ice_common.c` facilities are intended for cross-file use, especially firmware AQ calls, scheduler/VSI queue control, and link/PHY configuration.

Risks:
- This header is large and broad; it exposes many firmware-facing primitives directly, so call-site discipline matters more than type-level restriction.
- ABI-sensitive helpers like `ice_pack_txq_ctx`/`ice_pack_txtime_ctx` are exported; callers can build hardware payloads directly, which increases coupling to exact bit layouts.

Study notes:
- Useful as an index of control-plane capabilities: group declarations mentally into init/reset, AQ transport, PHY/link, queue/scheduler, telemetry, and auxiliary device access.
- The register macros here matter when reviewing CGU/FEC/sideband code paths in `ice_common.c`; they are part of the visible hardware contract in this subset.
