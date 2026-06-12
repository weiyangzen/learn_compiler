# Chunk Research: chunk_29dbf77b8737_0002

Source path: `sources/linux/drivers/scsi/qla4xxx/ql4_os.c`
Line range: 8900-9958

## Scope

This chunk is the final segment of `ql4_os.c`. It begins in the trailing comment for `qla4xxx_prevent_other_port_reinit()` and covers adapter removal, flash DDB session teardown, DMA mask setup, SCSI device initialization, active SRB lookup/removal, SCSI error-handler callbacks, host reset helpers, PCI AER callbacks, PCI device IDs, PCI driver registration, module init/exit, and module metadata.

Most functions here are static callbacks reached through SCSI, iSCSI, PCI, or module registration structures. The only non-static function defined in this range is `qla4xxx_del_from_active_array()`, which is declared in `ql4_glbl.h` and used by response/error paths outside this chunk.

## APIs And Callback Surface

- `qla4xxx_prevent_other_port_reinit(struct scsi_qla_host *ha)` at lines 8906-8934 is an internal ISP4xxx dual-port removal helper. It locates the sibling PCI function and sets `AF_HA_REMOVAL` on the other adapter to stop reinitialization during unload or hotplug removal.
- `qla4xxx_destroy_ddb(struct scsi_qla_host *ha, struct ddb_entry *ddb_entry)` at lines 8936-8981 logs out and clears one firmware DDB entry. It allocates a DMA buffer, polls firmware DDB state until the session is inactive or failed, frees the buffer, then clears the firmware database entry.
- `qla4xxx_destroy_fw_ddb_session(struct scsi_qla_host *ha)` at lines 8983-9007 iterates all firmware DDB indexes and tears down driver/iSCSI state for `FLASH_DDB` entries.
- `qla4xxx_remove_adapter(struct pci_dev *pdev)` at lines 9012-9045 is the PCI `.remove` callback installed in `qla4xxx_pci_driver` at lines 9892-9898.
- `qla4xxx_config_dma_addressing(struct scsi_qla_host *ha)` at lines 9051-9060 configures a 64-bit coherent DMA mask with 32-bit fallback. It is called by the probe path outside this chunk.
- `qla4xxx_sdev_init(struct scsi_device *sdev)` at lines 9062-9080 is the SCSI `.sdev_init` callback registered in the host template outside this chunk. It binds `sdev->hostdata` to the session DDB and sets queue depth from `ql4xmaxqdepth`.
- `qla4xxx_del_from_active_array(struct scsi_qla_host *ha, uint32_t index)` at lines 9089-9111 is externally visible within the driver. It maps a SCSI tag to `struct scsi_cmnd`, extracts the private `struct srb`, adjusts `ha->iocb_cnt`, and marks `host_scribble` as `MAX_SRBS` when the command had valid DMA state.
- `qla4xxx_eh_abort()`, `qla4xxx_eh_device_reset()`, `qla4xxx_eh_target_reset()`, and `qla4xxx_eh_host_reset()` at lines 9214-9488 are SCSI error-handler callbacks registered through the host template outside this range.
- `qla4xxx_host_reset(struct Scsi_Host *shost, int reset_type)` at lines 9541-9594 is the SCSI host reset sysfs/application callback registered as `.host_reset` outside this chunk.
- `qla4xxx_pci_error_detected()`, `qla4xxx_pci_mmio_enabled()`, `qla4xxx_pci_slot_reset()`, and `qla4xxx_pci_resume()` at lines 9611-9842 implement `struct pci_error_handlers qla4xxx_err_handler`, installed into the PCI driver at line 9897.
- `qla4xxx_pci_tbl` at lines 9851-9889 matches QLogic ISP4010, ISP4022, ISP4032, ISP8022, ISP8324, and ISP8042 device IDs, and is exported with `MODULE_DEVICE_TABLE(pci, ...)`.
- `qla4xxx_module_init()` and `qla4xxx_module_exit()` at lines 9900-9950 are the module entry/exit points installed by `module_init()` and `module_exit()` at lines 9952-9953.

## Control Flow

Adapter removal starts in `qla4xxx_remove_adapter()`. If `pci_is_enabled()` is false, removal returns because probe failure already cleaned resources. Otherwise it loads `ha` from `pci_get_drvdata()`, marks the sibling ISP4xxx function for removal when applicable, destroys iSCSI interface and boot sysfs objects, destroys firmware DDB sessions, removes 8xxx sysfs attributes and flashnode sysfs DDBs, removes the SCSI host, frees adapter resources, drops the SCSI host reference, and disables the PCI device.

Flash DDB teardown is split into per-DDB and all-DDB helpers. `qla4xxx_destroy_fw_ddb_session()` scans `MAX_DDB_ENTRIES`, finds mapped `FLASH_DDB` entries, and calls `qla4xxx_destroy_ddb()`. The per-DDB helper first sends a logout with `LOGOUT_OPTION_CLOSE_SESSION`; on success it allocates a coherent `struct dev_db_entry` buffer and polls `qla4xxx_get_fwddb_entry()` once per second until `DDB_DS_NO_CONNECTION_ACTIVE`, `DDB_DS_SESSION_FAILED`, mailbox error, or `LOGOUT_TOV` expiry. Regardless of logout or polling outcome it eventually calls `qla4xxx_clear_ddb_entry()`. The caller then compensates for an earlier `module_put()` by calling `try_module_get()`, destroys the iSCSI endpoint, frees the DDB object, and tears down the iSCSI session.

SCSI command wait logic is tag-based. `qla4xxx_eh_wait_for_commands()` scans `ha->host->can_queue` tags with `scsi_host_find_tag()`, filters by SCSI target and optional SCSI device, and calls `qla4xxx_eh_wait_on_command()` for matching commands. `qla4xxx_eh_wait_on_command()` treats a NULL `qla4xxx_cmd_priv(cmd)->srb` as completion and otherwise sleeps in two-second intervals until `EH_WAIT_CMD_TOV` loop depletion. If PCI AER is in progress or the channel is offline, it returns immediately.

The abort path logs the command, checks for register disconnect with `qla4xxx_isp_check_reg()`, takes `ha->hardware_lock`, looks up the command SRB, takes an SRB kref, and releases the lock. It sends `qla4xxx_abort_task()`, drops the kref via `qla4xxx_srb_compl`, optionally waits for command completion, logs the result, and returns `SUCCESS` or `FAILED`.

Device and target reset paths both gate through `iscsi_block_scsi_eh()`, validate adapter register access, issue firmware mailbox resets (`qla4xxx_reset_lun()` or `qla4xxx_reset_target()`), wait for outstanding commands to drain, and send a marker IOCB (`MM_LUN_RESET` or `MM_TGT_WARM_RESET`). Device reset scopes the wait to one `scsi_device`; target reset passes NULL for `sdev` and waits for all commands on the target.

EH host reset first checks PCI/register connectivity. For ISP8324/ISP8042 with `ql4xdontresethba`, it sets the IDC dont-reset bit. If reset is prohibited by module parameter or peer protocol IDC state, it may abort active commands when the SCSI host is in `SHOST_RECOVERY`, then returns `FAILED`. Otherwise it waits for the HBA to be online, sets either `DPC_RESET_HA_FW_CONTEXT` for 8xxx adapters or `DPC_RESET_HA` for older adapters, calls `qla4xxx_recover_adapter()`, and maps its result to SCSI `SUCCESS` or `FAILED`.

Application/sysfs host reset handles `SCSI_ADAPTER_RESET` by setting `DPC_RESET_HA`. For `SCSI_FIRMWARE_RESET`, 8xxx adapters get `DPC_RESET_HA_FW_CONTEXT`, while non-8xxx adapters perform a direct `qla4xxx_context_reset()` by saving the primary ACB, disabling it, waiting for disable completion, and restoring it. When a full 83xx/84xx reset is requested it also sets `GRACEFUL_RESET_BIT1` in `QLA83XX_IDC_DRV_CTRL` before `qla4xxx_recover_adapter()`.

PCI AER flow follows Linux PCI error-handler state transitions. `error_detected()` clears `AF_EEH_BUSY` for normal I/O, sets it and tears down IRQs/device access for frozen I/O, or marks permanent failure and aborts active commands for permanent failure. `mmio_enabled()` only reports recovered for supported 8xxx devices. `slot_reset()` restores PCI state, re-enables the device, disables interrupts, and for 8xxx devices runs `qla4_8xxx_error_recovery()`. `resume()` waits for online state and clears `AF_EEH_BUSY`.

8xxx AER recovery decides reset ownership differently by generation. ISP8022 walks lower PCI functions until it finds an enabled function, treating function 0 or no lower enabled function as reset owner. ISP8324/ISP8042 defer to `qla4_83xx_can_perform_reset()` and force `fn = 0` when iSCSI owns reset. The owner sets CRB device state to cold, updates IDC registers, initializes the adapter, and publishes ready/failed state plus driver-active bits under IDC locking. Non-owners wait for device state ready, initialize their firmware context, and mark themselves active.

Module init optionally enables queue-depth tracking in `qla4xxx_driver_template`, creates the SRB slab cache, builds `qla4xxx_version_str`, registers the iSCSI transport, registers the PCI driver, and unwinds in reverse order on failure. Module exit unregisters PCI first, unregisters the iSCSI transport, then destroys the SRB cache.

## State And Data Effects

- Adapter flags touched in this chunk include `AF_HA_REMOVAL`, `AF_EEH_BUSY`, `AF_PCI_CHANNEL_IO_PERM_FAILURE`, `AF_ONLINE`, `AF_LINK_UP`, and `AF_FW_RECOVERY`. These flags coordinate removal, PCI error recovery, firmware recovery, and online/link status with the rest of the driver.
- DPC flags touched here include `DPC_RESET_HA`, `DPC_RESET_HA_FW_CONTEXT`, and `DPC_RESET_ACTIVE`. These drive reset mode selection and prevent overlapping reset activity.
- `qla4xxx_sdev_init()` stores a `struct ddb_entry *` in `sdev->hostdata`; later EH reset callbacks rely on `cmd->device->hostdata` being this DDB pointer.
- `qla4xxx_del_from_active_array()` mutates `ha->iocb_cnt` and `cmd->host_scribble` for commands whose SRB has `SRB_DMA_VALID`. It does not itself clear the command private `srb`; completion cleanup is delegated to the caller and `qla4xxx_srb_compl()`.
- Removal destroys sysfs objects (`qla4xxx_destroy_ifaces()`, `iscsi_boot_destroy_kset()`, `qla4xxx_sysfs_ddb_remove()`), iSCSI endpoint/session objects, flash DDB objects, IRQs/workqueues/timers through `qla4xxx_free_adapter()`, and finally disables the PCI device.
- `qla4xxx_context_reset()` allocates coherent DMA memory for an ACB, exchanges that buffer with firmware through mailbox helpers, and waits on `ha->disable_acb_comp`.
- AER frozen-state handling disables the PCI device before returning `PCI_ERS_RESULT_NEED_RESET`; slot reset later restores config state and calls `pci_enable_device()`.
- `qla4_8xxx_error_recovery()` writes 8xxx CRB device and driver state registers, manipulates IDC locks, and invokes `ha->isp_ops->enable_intrs()` or `qla4xxx_free_irqs()` depending on recovery success.
- `qla4xxx_module_init()` initializes global module state: `srb_cachep`, `qla4xxx_version_str`, `qla4xxx_scsi_transport`, and the registered PCI driver.

## Dependencies

- Core kernel subsystems: PCI driver core, PCI AER, DMA API, SCSI midlayer, libiscsi transport, module loader, slab cache, krefs, completions, jiffies timers, sleeping waits, and atomic PCI enable counts.
- Driver structures and flags come from `ql4_def.h`: `struct scsi_qla_host`, `struct ddb_entry`, `struct srb`, `struct qla4xxx_cmd_priv`, `AF_*` bits, `DPC_*` bits, `FLASH_DDB`, `SRB_DMA_VALID`, adapter-generation helpers, `adapter_up()`, and CRB direct read/write wrappers.
- Mailbox and firmware helpers outside this chunk include `qla4xxx_session_logout_ddb()`, `qla4xxx_get_fwddb_entry()`, `qla4xxx_clear_ddb_entry()`, `qla4xxx_abort_task()`, `qla4xxx_reset_lun()`, `qla4xxx_reset_target()`, `qla4xxx_disable_acb()`, `qla4xxx_get_acb()`, and `qla4xxx_set_acb()`.
- Reset/recovery helpers outside this chunk include `qla4xxx_isp_check_reg()`, `qla4xxx_recover_adapter()`, `qla4xxx_initialize_adapter()`, `qla4xxx_abort_active_cmds()`, `qla4xxx_fail_session()`, `qla4xxx_process_aen()`, `qla4xxx_send_marker_iocb()`, `qla4xxx_free_irqs()`, and `qla4xxx_free_adapter()`.
- 8xxx/83xx-specific dependencies include `qla4_8xxx_update_idc_reg()`, `qla4_8xxx_clear_drv_active()`, `qla4_8xxx_set_drv_active()`, `qla4_83xx_can_perform_reset()`, `qla4_83xx_set_idc_dontreset()`, `qla4_83xx_idc_dontreset()`, `qla4_83xx_rd_reg()`, and `qla4_83xx_wr_reg()`.
- Constants such as `ISP4XXX_PCI_FN_1`, `ISP4XXX_PCI_FN_2`, `MAX_DDB_ENTRIES`, `MAX_SRBS`, `LOGOUT_TOV`, `HBA_ONLINE_TOV`, `EH_WAIT_CMD_TOV`, `DISABLE_ACB_TOV`, `QLA8XXX_DEV_*`, and PCI device IDs are defined outside this chunk.
- The callback registration context is partially outside this range: the SCSI host template and iSCSI transport template are defined earlier in `ql4_os.c`; this chunk contains only some callback definitions and the final PCI/module registrations.

## Risks And Failure Modes

- `qla4xxx_prevent_other_port_reinit()` checks `other_pdev->enable_cnt` directly before using `pci_get_drvdata()`. If sibling driver state is changing concurrently, the helper relies on PCI/device-driver lifetime rules and the `pci_dev` reference from `pci_get_domain_bus_and_slot()` to avoid stale access.
- `qla4xxx_destroy_ddb()` clears the firmware DDB entry even if logout fails, DMA allocation fails, firmware DDB polling fails, or timeout expires. That may be intentional teardown behavior, but it means error paths still destroy firmware state.
- Flash DDB teardown manipulates module references with `try_module_get(qla4xxx_iscsi_transport.owner)` because setup previously decremented the module reference. A mismatch with the setup path would create unload-reference imbalance.
- `qla4xxx_del_from_active_array()` assumes callers hold the correct synchronization when required. `qla4xxx_abort_active_cmds()` calls it under `ha->hardware_lock`, but ISR and response paths outside this chunk must also coordinate correctly around command private data and `ha->iocb_cnt`.
- The EH wait helper returns immediately during PCI offline/AER busy conditions. Callers interpret zero as not completed, so abort/reset flows may fail fast while AER recovery owns cleanup. This interaction must be reconciled with PCI error recovery semantics in adjacent code.
- Device and target reset depend on `sdev->hostdata` being populated by `qla4xxx_sdev_init()`. If a command reaches EH before that initialization or after teardown clears related state, resets fail with no firmware reset attempt.
- `qla4xxx_eh_device_reset()` contains an explicit `FIXME` to wait for the HBA to go online before issuing LUN reset. Current behavior only checks register accessibility, not full online/link state.
- `qla4xxx_context_reset()` does not check whether `wait_for_completion_timeout()` actually completed before restoring the ACB. Firmware that never signals disable completion may still receive `SET_ACB` after timeout.
- `qla4xxx_host_reset()` has no default error for unknown `reset_type`; unrecognized values fall through to `recover_adapter` without setting a reset bit unless one was already set.
- AER slot reset currently has a recovery implementation only for `is_qla80XX(ha)`. Supported AER devices are also 8xxx by `is_aer_supported()`, so this is consistent today, but any future supported non-8xxx device would return disconnect unless this flow is extended.
- `qla4_8xxx_error_recovery()` has different ownership rules for 8022 versus 83xx/84xx. Incorrect `fn` ownership decisions can lead to multiple functions resetting shared firmware or no function publishing ready state.
- Module init mutates the global `qla4xxx_driver_template.track_queue_depth` before registration. Since this is global template state, the module parameter applies to all hosts and cannot vary per adapter.

## Unresolved Cross-Chunk References

- Lines before 8900 contain the start of the `qla4xxx_prevent_other_port_reinit()` comment and the declarations/templates that register the SCSI EH, `sdev_init`, and host-reset callbacks.
- The full probe path is outside this chunk. It allocates `ha`, chooses `isp_ops`, initializes locks/completions/workqueues, calls `qla4xxx_config_dma_addressing()`, sets `host->can_queue`, and stores PCI driver data consumed here.
- The implementation of `qla4xxx_recover_adapter()` is outside this chunk and is central to host reset and AER recovery outcomes.
- The active-command lifecycle is split across queueing, ISR completion, `qla4xxx_del_from_active_array()`, and `qla4xxx_srb_compl()`. This chunk shows only the tag-to-SRB removal helper and EH callers.
- Firmware mailbox command details for logout, abort task, LUN reset, target reset, DDB read/clear, and ACB get/disable/set are implemented in `ql4_mbx.c`, not in this chunk.
- `qla4xxx_free_adapter()`, sysfs flashnode creation/removal details, iSCSI session creation, and the earlier module parameters such as `ql4xdisablesysfsboot`, `ql4xmaxqdepth`, `ql4xqfulltracking`, and `ql4xdontresethba` are defined outside this range.
- Hardware-specific `isp_ops` implementations and 8xxx/83xx IDC helpers are in other chunks/files. This segment calls through those operations but does not define register access, interrupt control, firmware reset, or chip reset behavior.
- This range ends the source file at line 9958. There are no later definitions in `ql4_os.c`; all unresolved behavior must come from earlier chunks or other driver files.
