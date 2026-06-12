# Chunk Research: chunk_0ee9d719a1c4_0002

Source path: `sources/linux/drivers/scsi/smartpqi/smartpqi_init.c`  
Line range: 9282-11224

## Scope And Role

This chunk is the tail of `smartpqi_init.c`. It begins with the closing brace of `pqi_take_ctrl_devices_offline()` from the previous chunk, then defines the PCI driver entry points, shutdown and power-management paths, module-parameter post-processing, the supported PCI device ID table, module init/exit registration, and `pqi_verify_structures()`.

The runtime role of this slice is driver lifecycle integration with the Linux PCI, SCSI, SAS transport, and PM subsystems. The compile-time role is ABI/layout enforcement for controller register blocks, request/response IUs, BMIC data structures, and queue sizing constants.

## APIs And Data

- `pqi_print_ctrl_info()` at lines 9284-9295 logs the controller description from `pci_device_id.driver_data`, falling back to `"Microchip Smart Family Controller"`.
- `pqi_pci_probe()` at lines 9297-9350 is the PCI probe callback. It prints controller info, optionally rejects wildcard-matched subsystem IDs, assigns a NUMA node if the device has none, allocates `struct pqi_ctrl_info`, stores `pci_dev`, runs PCI setup with `pqi_pci_init()`, and runs controller setup with `pqi_ctrl_init()`. On either setup failure it calls `pqi_remove_ctrl()`.
- `pqi_pci_remove()` at lines 9352-9376 is the PCI remove callback. It retrieves `ctrl_info`, distinguishes surprise removal by reading `PCI_SUBSYSTEM_VENDOR_ID` as `0xffff`, flushes cache only for graceful removal, and tears the controller down through `pqi_remove_ctrl()`.
- `pqi_crash_if_pending_command()` at lines 9378-9392 scans `ctrl_info->io_request_pool` up to `max_io_slots` and issues `WARN_ON()` for any request with a nonzero refcount. The pair of `WARN_ON(scmd != NULL)` and `WARN_ON(scmd == NULL)` intentionally warns for both SML I/O and driver-originated outstanding commands.
- `pqi_shutdown()` at lines 9394-9431 is the PCI shutdown callback. It waits for OFA completion, blocks SCSI requests, device reset, and controller requests, waits for quiescence, flushes controller cache with `RESTART` or `SHUTDOWN` depending on `system_state`, checks for pending commands, resets the controller, and unblocks device reset.
- `pqi_process_lockup_action_param()` at lines 9433-9450 maps the string module parameter `pqi_lockup_action_param` to `pqi_lockup_action` through `pqi_lockup_actions`.
- `pqi_process_ctrl_ready_timeout_param()` at lines 9452-9471 clamps `pqi_ctrl_ready_timeout_secs` into the supported 30 second to 30 minute range and propagates it to `sis_ctrl_ready_timeout_secs`.
- `pqi_process_module_params()` at lines 9473-9477 invokes both module-parameter processors during module init.
- Under `CONFIG_PM`, `pqi_get_flush_cache_shutdown_event()` at lines 9481-9487 special-cases subsystem device `0x1304` to use `RESTART`; other suspend/poweroff flushes use `SUSPEND`.
- Under `CONFIG_PM`, `pqi_suspend_or_freeze()` at lines 9489-9520 is shared by suspend and freeze. It quiesces the controller, optionally flushes cache for suspend, stops the heartbeat timer, checks for pending commands, frees IRQs, and clears `controller_online` and `pqi_mode_enabled`.
- `pqi_suspend()`, `pqi_resume_or_restore()`, `pqi_freeze()`, `pqi_thaw()`, and `pqi_poweroff()` at lines 9522-9592 provide PM callback bodies. Resume/restore requests IRQs, unblocks reset/request/scan paths, waits `PQI_POST_RESET_DELAY_SECS`, then calls `pqi_ctrl_init_resume()`. Thaw requests IRQs, marks the controller online and PQI mode enabled, and unblocks paths without reinitializing. Poweroff flushes cache and returns success.
- `pqi_pm_ops` at lines 9594-9601 wires suspend, resume, freeze, thaw, poweroff, and restore into the device PM core.
- `pqi_pci_id_table[]` at lines 9605-10676 lists supported SmartPQI controllers. Entries are mostly `PCI_DEVICE_SUB(PCI_VENDOR_ID_ADAPTEC2, 0x028f, subvendor, subdevice)` across many OEM and vendor subsystem IDs, followed by a wildcard subsystem entry and a zero terminator.
- `MODULE_DEVICE_TABLE(pci, pqi_pci_id_table)` at line 10678 exports the PCI modalias table.
- `pqi_pci_driver` at lines 10680-10691 binds the driver name, ID table, probe, remove, shutdown, and optional PM operations.
- `pqi_init()` at lines 10693-10712 is the module init function. It logs the driver name, runs `pqi_verify_structures()` and `sis_verify_structures()`, attaches the SAS transport with `sas_attach_transport(&pqi_sas_transport_functions)`, processes module params, and registers the PCI driver. If PCI registration fails, it releases the SAS transport.
- `pqi_cleanup()` at lines 10714-10718 unregisters the PCI driver and releases the SAS transport.
- `module_init(pqi_init)` and `module_exit(pqi_cleanup)` at lines 10720-10721 register module entry/exit points.
- `pqi_verify_structures()` at lines 10723-11224 is a compile-time assertion suite using `BUILD_BUG_ON()`, `offsetof()`, `sizeof()`, and `sizeof_field()` to verify controller register offsets, IU headers, AIO/RAID error info, device capability structures, admin request/response formats, RAID/AIO I/O requests, event structures, task-management structures, BMIC identify and sense-feature structures, queue element alignment/size limits, and reserved I/O slot limits.

## Control Flow

Probe control flow is linear with one cleanup path. `pqi_pci_probe()` rejects disabled wildcard matches before allocation, computes a usable NUMA node, allocates `ctrl_info`, then calls `pqi_pci_init()` followed by `pqi_ctrl_init()`. Any failure after allocation jumps to `error`, where `pqi_remove_ctrl()` is responsible for unwinding partially initialized state.

Remove control flow first determines whether the device is still config-space readable. A `0xffff` subsystem vendor ID is treated as surprise removal, which skips the cache flush. Any other value is graceful removal, so `pqi_flush_cache(ctrl_info, RESTART)` is attempted before `pqi_remove_ctrl()`.

Shutdown and suspend/freeze use the same high-level quiesce sequence: wait for OFA completion, block new external and internal activity, and wait until outstanding controller requests drain. Shutdown then flushes cache, checks pending commands, resets the controller, and unblocks device reset. Suspend/freeze stops interrupts and marks the controller offline/PQI mode disabled; suspend also flushes cache, while freeze does not.

Resume/restore and thaw diverge. Resume/restore requests IRQs, unblocks paths, waits a post-reset delay, then performs controller resume initialization. Thaw only restores IRQs, marks controller state online/PQI enabled, and unblocks paths, because freeze did not fully reset/reinitialize the controller in this chunk.

Module init performs compile-time-like runtime calls first (`pqi_verify_structures()`, `sis_verify_structures()`), attaches SAS transport before registering the PCI driver, and releases the SAS transport if PCI registration fails. Cleanup unregisters PCI first, then releases the transport, which prevents active PCI devices from referencing a released transport template.

`pqi_verify_structures()` has no runtime branching beyond compile-time assertion expansion. Its control-flow effect is build failure if any hardware-facing layout or queue invariant is wrong.

## State

- `struct pqi_ctrl_info` state mutated here includes `numa_node`, `pci_dev`, `ctrl_removal_state`, `controller_online`, and `pqi_mode_enabled`.
- `ctrl_info->io_request_pool`, `max_io_slots`, per-request `refcount`, and `scmd` are inspected during shutdown/suspend pending-command checks.
- Module parameters visible here include `pqi_disable_device_id_wildcards`, `pqi_lockup_action_param`, and `pqi_ctrl_ready_timeout_secs`.
- Global/module state updated here includes `pqi_lockup_action`, `sis_ctrl_ready_timeout_secs`, and `pqi_sas_transport_template`.
- PCI subsystem state is represented by `pqi_pci_id_table`, `pqi_pci_driver`, and per-device drvdata retrieved with `pci_get_drvdata()`.
- PM state is represented through `pqi_pm_ops` and controller flags toggled during suspend/freeze/thaw.
- Compile-time state consists of struct layouts and constants asserted by `pqi_verify_structures()`: PQI/SIS register maps, admin and operational queue element sizes, request/response IU ABI, BMIC wire formats, supported event table size, and reserved I/O slot limits.

## Dependencies

This chunk depends on Linux PCI APIs and types: `struct pci_dev`, `struct pci_device_id`, `struct pci_driver`, `PCI_DEVICE_SUB`, `PCI_ANY_ID`, `MODULE_DEVICE_TABLE`, `pci_get_drvdata()`, `pci_read_config_word()`, `pci_register_driver()`, `pci_unregister_driver()`, `PCI_SUBSYSTEM_VENDOR_ID`, and vendor ID macros.

It depends on Linux device/PM infrastructure: `struct device`, `dev_info()`, `dev_warn()`, `dev_err()`, `dev_to_node()`, `set_dev_node()`, `to_pci_dev()`, `struct dev_pm_ops`, `CONFIG_PM`, `system_state`, `SYSTEM_RESTART`, `ssleep()`, and `__maybe_unused`.

It depends on Linux NUMA, atomic, warning, and build-assert helpers: `NUMA_NO_NODE`, `cpu_to_node()`, `atomic_read()`, `WARN_ON()`, `BUILD_BUG_ON()`, `offsetof()`, `sizeof_field()`, and `ARRAY_SIZE()`.

It depends on SCSI/SAS transport state from other files: `struct scsi_cmnd`, `sas_attach_transport()`, `sas_release_transport()`, `pqi_sas_transport_functions`, and the global `pqi_sas_transport_template` consumed earlier when creating SCSI hosts.

Most driver-specific functions called here are defined earlier in this source file or related SmartPQI files: `pqi_alloc_ctrl_info()`, `pqi_pci_init()`, `pqi_ctrl_init()`, `pqi_remove_ctrl()`, `pqi_flush_cache()`, `pqi_wait_until_ofa_finished()`, request/reset/scan block and unblock helpers, `pqi_ctrl_wait_until_quiesced()`, `pqi_reset()`, `pqi_stop_heartbeat_timer()`, `pqi_free_irqs()`, `pqi_request_irqs()`, `pqi_ctrl_init_resume()`, and `sis_verify_structures()`.

The compile-time checks depend on all PQI and BMIC structure definitions and constants being visible before this chunk, including `struct pqi_ctrl_registers`, `struct pqi_iu_header`, `struct pqi_aio_error_info`, `struct pqi_raid_error_info`, `struct pqi_device_registers`, `struct pqi_general_admin_request`, `struct pqi_general_admin_response`, `struct pqi_raid_path_request`, `struct pqi_aio_path_request`, `struct pqi_io_response`, `struct pqi_general_management_request`, `struct pqi_device_capability`, event and task-management structures, BMIC identify/sense-feature structures, `PQI_OPERATIONAL_IQ_ELEMENT_LENGTH`, `PQI_OPERATIONAL_OQ_ELEMENT_LENGTH`, `PQI_QUEUE_ELEMENT_LENGTH_ALIGNMENT`, `PQI_NUM_SUPPORTED_EVENTS`, `pqi_supported_event_types`, `PQI_RESERVED_IO_SLOTS`, and maximum outstanding request constants.

## Risks And Edge Cases

- The chunk begins at line 9282 with only the closing brace of `pqi_take_ctrl_devices_offline()`. The body and behavior of that function are in the previous chunk.
- `pqi_pci_probe()` uses a broad wildcard subsystem entry unless `pqi_disable_device_id_wildcards` is set. This improves compatibility but can bind unsupported subsystem devices; the module parameter provides an escape hatch.
- The probe cleanup path delegates all partial-initialization unwinding to `pqi_remove_ctrl()`. That routine must tolerate states where `pqi_pci_init()` or `pqi_ctrl_init()` failed partway through.
- Surprise-removal detection relies on reading `PCI_SUBSYSTEM_VENDOR_ID` as `0xffff`. If config-space access fails differently, cache flushing and removal state classification may be wrong.
- Cache flush return values are logged but not propagated in remove, shutdown, suspend, and poweroff paths. These lifecycle callbacks continue teardown or power transition even after flush failure.
- `pqi_crash_if_pending_command()` deliberately fires a warning for any outstanding request, but it is invoked late in shutdown and suspend/freeze after quiescing. Any real warning here suggests a request leak, a quiesce bug, or unexpected controller/driver activity.
- Suspend/freeze callbacks assume `pci_get_drvdata()` returns a valid `ctrl_info`; unlike shutdown/remove, they do not null-check it.
- `pqi_suspend_or_freeze()` ignores the return value from `pqi_flush_cache()` during suspend. Power-management callers will see success even if cache flush failed.
- `pqi_poweroff()` also ignores `pqi_flush_cache()` failure and always returns success.
- `pqi_resume_or_restore()` unblocks request/reset/scan paths before `pqi_ctrl_init_resume()` succeeds. If resume initialization fails after unblocking, callers need to understand whether other parts of the driver re-block or recover.
- `pqi_thaw()` sets `controller_online` and `pqi_mode_enabled` before unblocking requests; it does not call the full resume initializer, so it relies on freeze preserving controller mode and queue state sufficiently.
- The PCI ID table includes a final `PCI_ANY_ID, PCI_ANY_ID` subsystem match. The wildcard warning in probe is therefore part of normal operation for IDs not explicitly listed.
- `pqi_get_flush_cache_shutdown_event()` hard-codes one subsystem device (`0x1304`) to use `RESTART` instead of `SUSPEND`; any similar hardware quirk must be added manually.
- `pqi_verify_structures()` is intentionally brittle. Any compiler packing change, structure edit, or protocol constant update that alters hardware ABI layout fails the build. That is desirable for hardware-facing structures, but it means refactors must update both structure definitions and these assertions together.
- `BUILD_BUG_ON(PQI_NUM_SUPPORTED_EVENTS != ARRAY_SIZE(pqi_supported_event_types))` couples a constant to a table defined elsewhere in the file. Adding/removing event types requires synchronized changes.

## Unresolved Cross-Chunk References

- The full body of `pqi_take_ctrl_devices_offline()` is immediately before this chunk; only its closing brace is present here.
- `pqi_lockup_actions`, `pqi_lockup_action`, `pqi_lockup_action_param`, `pqi_ctrl_ready_timeout_secs`, `pqi_disable_device_id_wildcards`, and module parameter declarations are defined earlier in `smartpqi_init.c`.
- `pqi_verify_structures()` is called before its definition in this chunk, so a forward declaration must exist earlier in the file.
- `pqi_sas_transport_template` is declared earlier in `smartpqi_init.c` and assigned in this chunk; it is also used earlier when creating SCSI hosts. `pqi_sas_transport_functions` is defined in `smartpqi_sas_transport.c`.
- `sis_ctrl_ready_timeout_secs` and `sis_verify_structures()` come from the SIS support code, not this chunk.
- The teardown, quiesce, reset, IRQ, and controller initialization helpers called by the lifecycle callbacks are outside this line range and determine most of the actual hardware behavior.
- The struct and constant definitions validated by `pqi_verify_structures()` are outside this chunk; this chunk only asserts their final layout and limits.
