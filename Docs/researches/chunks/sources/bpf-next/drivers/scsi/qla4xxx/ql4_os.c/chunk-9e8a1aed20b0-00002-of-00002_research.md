## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_os.c`

Partial view covering adapter removal, DMA setup, SCSI device init, SCSI error handling, PCI AER recovery, PCI driver registration, and module lifecycle for the QLogic iSCSI HBA driver.

Purpose: this chunk wires the qla4xxx driver into Linux PCI, SCSI, and iSCSI transport infrastructure. It handles teardown of firmware DDB sessions, SCSI EH abort/device/target/host resets, PCI error recovery callbacks, supported PCI IDs, and module init/exit.

Important symbols and configuration:
- `qla4xxx_remove_adapter()` tears down sysfs/iSCSI boot objects, firmware DDB sessions, sysfs DDB state, SCSI host, adapter resources, and PCI device state.
- `qla4xxx_destroy_ddb()` logs out a firmware DDB, polls firmware DDB state until disconnected/failed or timeout, frees DMA memory, then clears the DDB entry.
- `qla4xxx_destroy_fw_ddb_session()` iterates `MAX_DDB_ENTRIES`, only handling `FLASH_DDB` entries.
- `qla4xxx_config_dma_addressing()` prefers 64-bit coherent DMA and falls back to 32-bit.
- `qla4xxx_sdev_init()` attaches the session DDB to `sdev->hostdata` and sets queue depth using `ql4xmaxqdepth` or `QL4_DEF_QDEPTH`.
- `qla4xxx_eh_abort()`, `qla4xxx_eh_device_reset()`, `qla4xxx_eh_target_reset()`, and `qla4xxx_eh_host_reset()` implement SCSI EH callbacks.
- `qla4xxx_host_reset()` supports `SCSI_ADAPTER_RESET` and `SCSI_FIRMWARE_RESET`, with behavior gated by `ql4xdontresethba` and adapter generation checks.
- `qla4xxx_pci_error_detected()`, `qla4xxx_pci_mmio_enabled()`, `qla4xxx_pci_slot_reset()`, and `qla4xxx_pci_resume()` form `qla4xxx_err_handler`.
- `qla4xxx_pci_tbl` matches QLogic ISP4010, ISP4022, ISP4032, ISP8022, ISP8324, and ISP8042 PCI devices.
- `qla4xxx_module_init()` creates the SRB slab cache, registers the iSCSI transport, then registers the PCI driver.
- `qla4xxx_module_exit()` unregisters PCI and iSCSI transport state and destroys the SRB cache.

Dependencies visible in this chunk:
- Linux PCI APIs: `pci_get_domain_bus_and_slot`, `pci_dev_put`, `pci_register_driver`, `pci_unregister_driver`, `pci_enable_device`, `pci_disable_device`, `pci_restore_state`, PCI AER result types.
- Linux SCSI APIs: `scsi_remove_host`, `scsi_host_put`, `scsi_host_find_tag`, `scsi_change_queue_depth`, SCSI EH return codes.
- iSCSI transport/session APIs: `iscsi_register_transport`, `iscsi_unregister_transport`, `iscsi_destroy_endpoint`, `iscsi_session_teardown`, `iscsi_block_scsi_eh`, `iscsi_host_for_each_session`.
- DMA and timing APIs: `dma_alloc_coherent`, `dma_free_coherent`, `dma_set_mask_and_coherent`, `jiffies`, `HZ`, `msleep`, `schedule_timeout_uninterruptible`, completion timeout.
- Internal qla4xxx helpers and flags: `qla4xxx_recover_adapter`, `qla4xxx_initialize_adapter`, `qla4xxx_abort_active_cmds`, `qla4xxx_send_marker_iocb`, `AF_*`, `DPC_*`, `QLA_*`, adapter-family predicates.

Integration role:
- This is a Linux kernel driver boundary file: it connects lower-level qla4xxx firmware/mailbox/reset helpers to kernel driver registration and recovery callbacks.
- SCSI commands are linked to driver-private SRBs through `qla4xxx_cmd_priv(cmd)->srb`.
- Firmware/device database entries connect iSCSI sessions, endpoints, and SCSI devices through `ddb_entry`.
- PCI AER recovery coordinates with firmware recovery and active command abortion, especially for qla80xx-style adapters.
- Module initialization order matters: SRB cache first, iSCSI transport second, PCI driver last; exit reverses the external registrations.

Risks and sharp edges:
- Several timeout loops sleep in coarse intervals, e.g. logout polling and EH wait paths; recovery latency can be high.
- `qla4xxx_eh_wait_on_command()` returns `done`, but initializes `ret = SUCCESS` unused; callers depend on zero/nonzero behavior.
- PCI/AER paths manipulate flags, interrupts, and active commands; ordering is sensitive.
- `qla4xxx_destroy_fw_ddb_session()` calls `try_module_get()` before destroying endpoint/session, with a comment indicating prior refcount decrement elsewhere; this is subtle lifecycle coupling.
- `qla4xxx_prevent_other_port_reinit()` relies on PCI function numbering and `enable_cnt` state for dual-port coordination.
- Host reset behavior changes based on module/config flags like `ql4xdontresethba`, adapter family, and IDC state.

Study notes:
- Track the lifecycle of a `ddb_entry`: firmware logout, firmware state polling, endpoint destruction, DDB free, session teardown.
- For SCSI EH, follow the escalation path: abort command, LUN reset, target reset, host reset.
- For PCI AER, compare behavior for `io_normal`, `io_frozen`, and `perm_failure`.
- For qla80xx/qla83xx/qla84xx behavior, study IDC locking/state registers and reset-owner selection.
- Module-level globals such as `srb_cachep`, `qla4xxx_scsi_transport`, `qla4xxx_iscsi_transport`, and `qla4xxx_driver_template` are central integration points but defined outside this chunk.
