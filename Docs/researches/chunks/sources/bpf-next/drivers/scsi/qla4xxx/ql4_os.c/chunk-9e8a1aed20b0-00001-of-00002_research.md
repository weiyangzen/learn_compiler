## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_os.c`

Partial view of the QLogic qla4xxx iSCSI HBA Linux kernel driver. This chunk defines the driver’s OS-facing integration: module parameters, SCSI host template, iSCSI transport callbacks, PCI probe setup, DMA/mempool allocation, endpoint/session/connection lifecycle, CHAP and flash DDB management, sysfs export paths, timers, deferred processing, reset/recovery, and SCSI command submission.

Important configuration and symbols:
- Module parameters include `ql4xdisablesysfsboot`, `ql4xdontresethba`, `ql4xextended_error_logging`, `ql4xenablemsix`, `ql4xmaxqdepth`, `ql4xqfulltracking`, `ql4xsess_recovery_tmo`, `ql4xmdcapmask`, and `ql4xenablemd`.
- `qla4xxx_driver_template` wires the driver into the SCSI mid-layer via `queuecommand`, error handlers, timeout handling, device init, queue-depth control, host reset, and sysfs groups.
- `qla4xxx_iscsi_transport` exposes iSCSI offload capabilities and callbacks for sessions, connections, endpoints, PDU/task handling, interface parameters, CHAP, ping, flashnode sysfs, BSG, and host stats.
- `qla4xxx_isp_ops`, `qla4_82xx_isp_ops`, and `qla4_83xx_isp_ops` are hardware-family operation tables for PCI setup, interrupt control, firmware start/reset, IOCB handling, mailbox handling, register access, and IDC locking.
- `qla4_82xx_reg_tbl` and `qla4_83xx_reg_tbl` list firmware/debug register addresses used for 8xxx diagnostics.

Major implementation areas:
- CHAP handling: `qla4xxx_create_chap_list`, `qla4xxx_get_chap_by_index`, `qla4xxx_find_free_chap_index`, `qla4xxx_get_chap_list`, `qla4xxx_set_chap_entry`, and `qla4xxx_delete_chap` cache, enumerate, validate, update, and delete CHAP records stored in adapter flash.
- Interface configuration: `qla4xxx_get_iface_param`, `qla4xxx_iface_set_param`, `qla4xxx_set_ipv4`, `qla4xxx_set_ipv6`, and `qla4xxx_set_iscsi_param` translate libiscsi net/interface attributes into firmware address-control-block fields and flash updates.
- Endpoint/session/connection flow: `qla4xxx_ep_connect`, `qla4xxx_session_create`, `qla4xxx_conn_create`, `qla4xxx_conn_bind`, `qla4xxx_conn_start`, `qla4xxx_conn_destroy`, and related getters bridge userspace iSCSI objects to firmware DDB entries.
- SCSI I/O path: `qla4xxx_queuecommand` validates adapter/session state, allocates an `srb`, attaches it to command-private storage, and submits it through `qla4xxx_send_command_to_isp`; completion is reference-counted through `qla4xxx_srb_compl`.
- Task/PDU passthrough: `qla4xxx_alloc_pdu`, `qla4xxx_task_xmit`, `qla4xxx_task_work`, and `qla4xxx_task_cleanup` support non-SCSI iSCSI passthrough traffic using coherent DMA request/response buffers.
- Reset/recovery: `qla4xxx_hw_reset`, `qla4xxx_soft_reset`, `qla4xxx_recover_adapter`, `qla4_8xxx_watchdog`, and `qla4xxx_do_dpc` coordinate firmware health checks, chip reset, command aborts, DDB relogin, event processing, and request blocking/unblocking.
- Flash DDB/sysfs: many `qla4xxx_sysfs_ddb_*` helpers create, export, update, persist, login, logout, and delete flashnode entries, including sendtargets and normal target handling.
- Boot exposure: `qla4xxx_setup_boot_info`, `get_fw_boot_info`, `qla4xxx_get_boot_target`, and boot show/visibility callbacks integrate firmware-selected iSCSI boot data with `iscsi_boot_sysfs`.
- Probe path: `qla4xxx_probe_adapter` enables PCI, allocates the SCSI/iSCSI host, selects hardware ops, maps I/O, allocates DMA resources, initializes firmware, starts workqueues/timer, enables interrupts, exports sysfs state, builds DDB sessions, logs into flash DDBs, creates CHAP cache, and creates iSCSI ifaces.

Dependencies visible in this chunk:
- Linux kernel PCI, DMA, workqueue, timer, memory allocation, net address formatting/parsing, and sysfs APIs.
- SCSI mid-layer APIs such as `Scsi_Host`, `scsi_cmnd`, `scsi_add_host`, `scsi_done`, `scsi_block_requests`, and SCSI EH hooks.
- libiscsi transport/session/connection APIs such as `iscsi_session_setup`, `iscsi_conn_setup`, `iscsi_create_endpoint`, `iscsi_create_iface`, `iscsi_set_param`, `iscsi_block_session`, and flashnode helpers.
- Driver-local headers provide hardware structs, flags, mailbox/flash routines, register definitions, DDB helpers, debug macros, and qla80xx/qla83xx operations.

Integration role:
- This file is the central OS glue layer for the qla4xxx driver. It translates Linux SCSI/iSCSI operations into firmware mailbox/IOCB/DDB operations and reflects firmware-managed state back into libiscsi sysfs/session abstractions.
- It also owns much of adapter lifecycle control: PCI probe, DMA resource setup, interrupt/workqueue/timer orchestration, fatal-error recovery, boot-target discovery, and flash-backed target persistence.

Risks and sharp edges visible in the chunk:
- Several netlink/sysfs setters dereference typed values from `param_info->value` / `fnode_param->value` with minimal per-field length validation; malformed input lengths could be hazardous in kernel context.
- `qla4xxx_alloc_pdu` maps `task->data` before allocating coherent buffers, but the error path shown frees request/response buffers without unmapping `data_dma`.
- `qla4xxx_session_create` reserves a firmware DDB index before `iscsi_session_setup`; on setup failure, the visible path returns without clearing the reserved bit.
- CHAP index checks use `chap_index > max_chap_entries` / `chap_tbl_idx > max_chap_entries`; if indexes are zero-based, `== max_chap_entries` appears out of range.
- `qla4xxx_delete_chap` computes adapter-specific flash offsets, then later overwrites `offset` with `FLASH_CHAP_OFFSET | ...` before writing, which looks inconsistent with the 8xxx offset logic visible earlier in the same function.
- `qla4xxx_sysfs_ddb_set_param` copies `PORTAL_TYPE` using `strlen(fnode_sess->portal_type)` rather than an input length or destination bound.
- Many paths allocate DMA/vmalloc memory and then continue through complex exits; careful audit of every `goto` target is important before modifying these routines.
- Reset/DPC/session code is highly stateful, using many flag bits and atomic timers; changes can easily affect recovery, relogin, or unload behavior.

Study notes:
- Start with the two templates, `qla4xxx_driver_template` and `qla4xxx_iscsi_transport`, because they define the external contract this file implements.
- Then trace probe order in `qla4xxx_probe_adapter`: hardware ops selection, memory allocation, firmware initialization, workqueue/timer startup, boot info, DDB build, CHAP cache, iface creation.
- For I/O behavior, follow `qla4xxx_queuecommand` -> `qla4xxx_get_new_srb` -> `qla4xxx_send_command_to_isp` and completion through `qla4xxx_srb_compl`.
- For management behavior, follow flash DDB flow: export with `qla4xxx_sysfs_ddb_export`, creation with `qla4xxx_sysfs_ddb_add`, persistence with `qla4xxx_sysfs_ddb_apply`, login/logout with `qla4xxx_sysfs_ddb_login` / `qla4xxx_sysfs_ddb_logout`.
- For recovery, read `qla4xxx_timer`, `qla4_8xxx_watchdog`, `qla4xxx_do_dpc`, and `qla4xxx_recover_adapter` together; most fatal-state transitions are mediated through `dpc_flags`.
