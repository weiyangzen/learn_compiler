# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_common.c

Source group: `group-002495-9bdf49818032`
Grouped report: `Docs/researches/groups/group-002495-9bdf49818032_research.md`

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
