# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_mcp.c

Source group: `group-002620-81a9cdaefd4f`
Grouped report: `Docs/researches/groups/group-002620-81a9cdaefd4f_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_mcp.c`
- Purpose: implementation of the qed driver’s Management Controller Processor (MCP/MFW) control plane. It owns mailbox command submission, shared-memory discovery, asynchronous MFW event handling, link-state exchange, NVM access, recovery/error flows, resource locks, and feature negotiation.
- Important symbols:
  - Mailbox plumbing: `qed_mcp_cmd_init()`, `qed_load_mcp_offsets()`, `qed_mcp_cmd_and_union()`, `_qed_mcp_cmd_and_union()`, `qed_mcp_read_mb()`, `qed_mcp_handle_events()`.
  - State tracking: `struct qed_mcp_cmd_elem`, pending-command list under `cmd_lock`, `drv_mb_seq`, `drv_pulse_seq`, `b_block_cmd`, `mcp_hist`.
  - Load lifecycle: `qed_mcp_load_req()`, `__qed_mcp_load_req()`, `qed_mcp_load_done()`, `qed_mcp_unload_req()`, `qed_mcp_unload_done()`.
  - Link and PHY: `qed_mcp_handle_link_change()`, `qed_mcp_set_link()`, `qed_mcp_read_eee_config()`, `qed_mcp_get_media_type()`, `qed_mcp_get_transceiver_data()`, `qed_mcp_trans_speed_mask()`.
  - NVM and diagnostics: `qed_mcp_nvm_read()`, `qed_mcp_nvm_write()`, `qed_mcp_nvm_info_populate()`, `qed_mcp_send_raw_debug_data()`, mdump helpers, BIST helpers.
  - Resource arbitration: `qed_mcp_set_resc_max_val()`, `qed_mcp_get_resc_info()`, `qed_mcp_resc_lock()`, `qed_mcp_resc_unlock()`.
- Dependencies/configuration:
  - Hard-coupled to firmware ABI macros/structs from `qed_mfw_hsi.h` (`public_*`, `DRV_MSG_CODE_*`, `FW_MSG_CODE_*`, section math, link/transceiver/NVM bitfields).
  - Depends on core driver services from `qed.h`, `qed_hw.h`, `qed_cxt.h`, `qed_dcbx.h`, `qed_sriov.h`, `qed_reg_addr.h`.
  - Compile-time behavior changes via `CONFIG_QEDE`, `CONFIG_QED_SRIOV`, `CONFIG_QED_RDMA`, `CONFIG_QED_FCOE`, `CONFIG_QED_ISCSI`, `CONFIG_QED_LL2` in `qed_get_config_bitmap()`.
- Integration role:
  - Central bridge between host driver state and MFW shared scratchpad/mailbox ABI.
  - Feeds higher layers with link/UFP/DCBX/VF FLR/recovery events and pushes configuration back into firmware.
  - Acts as the only safe path for many privileged operations: PF/VF MSI-X setup, WoL, ESwitch mode, NVM config, engine affinity, lockdown status.
- Risks:
  - Concurrency is subtle: command list assumes at most one live pending command at the head, enforced with `cmd_lock`; misuse elsewhere could break mailbox sequencing.
  - Endianness matters: MFW mailbox payloads are explicitly BE in some paths (`qed_mcp_read_mb()`, driver version/MAC packing, ACK writes).
  - Timeout paths can permanently block future mailbox traffic via `b_block_cmd`; callers must tolerate `-EBUSY` after firmware hangs.
  - Many payload sizes are `u8`; callers must keep union payloads within `sizeof(union drv_union_data)` or commands fail.
  - Event-unload interaction is fragile: `QED_MCP_BYPASS_PROC_BIT` / `QED_MCP_IN_PROCESSING_BIT` coordinate teardown with asynchronous MFW messages.
- Study notes:
  - Start from `qed_mcp_cmd_and_union()` to understand the mailbox contract, then map command codes in `qed_mfw_hsi.h`.
  - `qed_mcp_handle_events()` is the async dispatch hub; each case points to a subsystem integration point.
  - Shared-memory rebasing after MCP reset is handled by `qed_mcp_reread_offsets()`; reset-awareness is built into normal command flow.
