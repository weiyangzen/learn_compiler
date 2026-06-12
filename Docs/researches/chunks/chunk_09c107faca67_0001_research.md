# Chunk Research: chunk_09c107faca67_0001

Source: `sources/linux/drivers/scsi/ipr.c`
Line range: 1-9237

## Scope

This chunk contains nearly the entire IBM Power RAID SCSI adapter driver implementation through early probe-time PCI error-recovery waiting. It covers module metadata and parameters, chip tables, command block allocation and dispatch, async host-controlled notifications, error logging, dump collection, sysfs attributes, SCSI mid-layer hooks, interrupt handling, error recovery, adapter reset/bring-up state machines, PCI EEH callbacks, and memory/resource allocation. The chunk stops inside `ipr_wait_for_pci_err_recovery`, so later probe IRQ/MSI setup, full PCI driver registration, remove/shutdown paths, and module init/exit are cross-chunk.

## Major APIs And Entry Points

- Module configuration: global module params `max_speed`, `log_level`, `fastfail`, `transop_timeout`, `debug`, `dual_ioa_raid`, `max_devs`, `number_of_msix`, and `fast_reboot` initialize runtime behavior. Chip configuration tables map PCI IDs to SIS32/SIS64 register layouts, command limits, MSI capability, and BIST method.
- Command lifecycle helpers: `ipr_init_ipr_cmnd`, `ipr_reinit_ipr_cmnd`, `__ipr_get_free_ipr_cmnd`, `ipr_get_free_ipr_cmnd`, `ipr_do_req`, `ipr_send_command`, and `ipr_send_blocking_cmd` are the internal command API. Commands are DMA-backed `struct ipr_cmnd` objects linked between per-HRRQ free and pending lists, with completion by interrupt/timer callbacks.
- Async adapter notifications: `ipr_send_hcam`, `ipr_process_ccn`, `ipr_process_error`, `ipr_handle_config_change`, and `ipr_handle_log_data` implement HCAM command issuance and recycling for config-change and error-log notifications.
- SCSI host template callbacks: `ipr_queuecommand`, `ipr_eh_abort`, `ipr_eh_dev_reset`, `ipr_eh_host_reset`, `ipr_sdev_init`, `ipr_sdev_configure`, `ipr_sdev_destroy`, `ipr_target_destroy`, `ipr_scan_finished`, `ipr_change_queue_depth`, `ipr_biosparam`, and `ipr_ioa_info` populate `driver_template`.
- Sysfs and bin attributes: host attributes expose firmware version/type, log level, diagnostics, online state, reset, firmware update, iopoll weight, async error log, optional trace, and optional dump. Device attributes expose adapter handle, resource path, device ID, resource type, and raw mode.
- Interrupt APIs: `ipr_isr` handles primary HRRQ and other adapter interrupts; `ipr_isr_mhrrq` handles multi-HRRQ vectors; `ipr_iopoll` provides optional irq_poll processing for SIS64 secondary HRRQs; `ipr_process_hrrq` decodes response handles and dispatches completed commands.
- Reset and bring-up APIs: `ipr_initiate_ioa_reset`, `_ipr_initiate_ioa_reset`, and `ipr_reset_ioa_job` route a multi-stage reset job through shutdown, optional microcode download, reset-alert/BIST/config restore, dump/unit-check handling, adapter enablement, HRRQ identification, inquiries, config query, resource table rebuild, mode page programming, supported-device setup, and final reset completion.
- PCI EEH APIs visible here: `ipr_pci_error_detected`, `ipr_pci_mmio_enabled`, `ipr_pci_frozen`, `ipr_pci_slot_reset`, and `ipr_pci_perm_failure` integrate with Linux PCI error recovery. The function `ipr_wait_for_pci_err_recovery` begins at the chunk boundary but is incomplete.
- Allocation/free APIs: `ipr_alloc_mem`, `ipr_alloc_cmd_blks`, `ipr_free_mem`, `ipr_free_cmd_blks`, `ipr_free_irqs`, and `ipr_free_all_resources` manage coherent DMA tables, HRRQs, HCAM buffers, resource entries, trace buffers, reset workqueues, IO mappings, PCI regions, and SCSI host references.

## Control Flow

### Normal I/O Submission And Completion

`ipr_queuecommand` is the SCSI mid-layer submission path. It chooses an HRRQ with `ipr_get_hrrq_index`, rejects commands if the queue is blocked/dead/removing, pulls a free `ipr_cmnd`, initializes its IOARCB, copies the SCSI CDB, sets request type and task attributes based on resource type and raw mode, builds SIS32 or SIS64 IOADLs with `scsi_dma_map`, then links the command to the HRRQ pending queue and writes its DMA address to the adapter inbound register. SIS64 sends a 64-bit address with size bits; SIS32 writes a 32-bit address.

Completion starts in `ipr_process_hrrq`, which consumes response queue entries while the toggle bit matches, validates command index bounds against the HRRQ's min/max range, traces IOASC completion, and moves commands to a local done queue. `ipr_isr`, `ipr_isr_mhrrq`, or `ipr_iopoll` then deletes timers and invokes each command's `fast_done` callback outside the response-queue scan. For normal SCSI commands this reaches `ipr_scsi_done`, which sets residual count, unmaps DMA, calls `scsi_done`, completes any error-handler wait completion, and returns the command to the free list. Non-zero IOASC sense keys enter `ipr_erp_start`.

### Error Recovery For SCSI Commands

`ipr_erp_start` translates adapter IOASC outcomes into SCSI results and optional sense data. It handles driver-generated reset errors, resource-handle failures, selection timeout, sync required, media errors, bus resets, device bus status with autosense, non-optimized resources, and a default SCSI sense-key mapping. Generic SCSI check conditions without autosense on non-NACA devices send `CANCEL_ALL_REQUESTS` before issuing `REQUEST_SENSE`. ERP reuses the original command block after `ipr_reinit_ipr_cmnd_for_erp`, preserving the original `scsi_cmd` and using the command's embedded sense buffer. `__ipr_erp_done` copies sense data, marks sync-complete needed for non-NACA models, clears `in_erp`, unmaps DMA, calls `scsi_done`, and frees the command.

SCSI EH abort/reset paths coordinate with the same pending command lists. `ipr_cancel_op` verifies the target command is still outstanding, issues `CANCEL_ALL_REQUESTS` as a blocking internal command, and escalates to bus reset in `ipr_abort_timeout` if cancel times out. Device reset uses `IPR_RESET_DEVICE` via `ipr_device_reset`, and host reset calls `ipr_initiate_ioa_reset` then waits for `reset_wait_q`.

### Adapter Async Notifications

`ipr_send_hcam` sends a Host Controlled Async command when the init HRRQ allows commands; otherwise it returns the HCAM buffer to the free list. Config-change HCAMs complete through `ipr_process_ccn`, which calls `ipr_handle_config_change` on success. That function creates or updates `ipr_resource_entry` objects from SIS32/SIS64 config table wrappers, marks entries for SCSI add/remove, moves stale entries to free lists, and reissues the HCAM.

Error-log HCAMs complete through `ipr_process_error`. Successful completions call `ipr_handle_log_data`, which decodes IOASC, optionally reports SCSI bus resets, applies `ipr_error_table` log policy, formats overlay-specific data, increments `errors_logged`, and triggers adapter reset for `IPR_IOASC_NR_IOA_RESET_REQUIRED`. Processed HCAMs move to `hostrcb_report_q` for sysfs retrieval, a fresh HCAM is reclaimed from `hostrcb_free_q` or `hostrcb_report_q`, and a new log HCAM is sent.

### Reset And Bring-Up Pipeline

Reset is a job-step state machine driven by `ipr_reset_ioa_job`. It repeatedly invokes `ipr_cmd->job_step` while steps return `IPR_RC_JOB_CONTINUE`; async steps return `IPR_RC_JOB_RETURN` after arming timers or issuing commands. Failures with a sense key go to `job_step_failed`, defaulting to `ipr_reset_cmd_failed`, which logs and restarts reset.

`ipr_initiate_ioa_reset` rejects already-dead adapters, adjusts dump state on nested resets, tracks retry limits, may take the IOA offline after repeated failures, and starts `_ipr_initiate_ioa_reset` at `ipr_reset_shutdown_ioa`. `_ipr_initiate_ioa_reset` blocks new SCSI commands, sets `in_reset_reload`, takes a reset command block, stores the requested shutdown type, and enters the reset job.

The main reset route is:

- `ipr_reset_shutdown_ioa`: optionally sends `IPR_IOA_SHUTDOWN`, or skips to reset alert.
- `ipr_reset_ucode_download`: if `ucode_sglist` is set by sysfs firmware update, sends `WRITE_BUFFER` download-and-save and unmaps in `ipr_reset_ucode_download_done`.
- `ipr_reset_alert`: masks/clears interrupts, alerts the microprocessor, and waits before BIST/config lock.
- `ipr_reset_wait_to_start_bist` and `ipr_reset_block_config_access`: wait for critical-operation/config-space access conditions.
- `ipr_reset_start_bist`, `ipr_reset_slot_reset`, and `ipr_reset_reset_work`: perform PCI config BIST, MMIO BIST, or PCIe warm reset depending on chip and `needs_warm_reset`.
- `ipr_reset_restore_cfg_space`: restores PCI state, restores PCI-X command settings, re-enables IRQ balancing, fails outstanding ops, handles unit-check/dump states, then chooses bringdown completion, dump wait, or IOA enablement.
- `ipr_reset_enable_ioa` / `ipr_reset_next_stage`: initialize HRRQ memory, enable interrupts, set endian swap for SIS64, signal doorbell/destructive diagnostics, and wait for operational transition or SIS64 IPL stages.
- `ipr_ioafp_identify_hrrq`: sends Identify Host RRQ for each HRRQ, including 64-bit DMA address bytes and selected HRRQ id when multiple vectors exist.
- Inquiry chain: standard inquiry, page 0, page 3, capabilities page 0xD0, page 0xC4, optional cache parameter service action.
- `ipr_ioafp_query_ioa_cfg` and `ipr_init_res_table`: fetch and reconcile adapter config table into resource entries.
- Mode page chain: optional dual-IOA RAID page 24 mode sense/select, page 28 mode sense/select for SCSI bus attributes, then supported-device setup.
- `ipr_set_supported_devs`: iterates disk-like resources and sends `IPR_SET_SUPPORTED_DEVICES`, then `ipr_ioa_reset_done` re-enables commands, starts HCAMs, reports a VSET bus reset, wakes reset waiters, and schedules SCSI unblocking/add/remove work.

Bringdown/quiesce follows related but shorter steps through HCAM cancellation, outstanding command checks, interrupt masking, and `ipr_ioa_bringdown_done`, which marks HRRQs dead and wakes waiters.

### Dump Collection

Dump support is conditional on `CONFIG_SCSI_IPR_DUMP`. `ipr_alloc_dump` allocates a `struct ipr_dump` plus page pointer array and transitions `sdt_state` to `WAIT_FOR_DUMP`. Reset/unit-check paths move through `GET_DUMP`, `READ_DUMP`, `ABORT_DUMP`, and `DUMP_OBTAINED`.

`ipr_get_ioa_dump` reads the adapter mailbox for an SDT pointer, validates SIS32 format when applicable, builds a driver dump header with version/location/type/trace entries, reads the adapter Smart Dump Table using `ipr_get_ldump_data_section`, then copies each valid SDT segment into page-sized buffers with `ipr_sdt_copy`. SIS64 dump reads are direct register address/data loops; SIS32 dump reads use mailbox handshakes with IO debug acknowledge bits. Sysfs `dump` reads serialize the driver dump, SDT, and dump pages. Krefs protect dump memory while worker/sysfs readers operate.

### Probe-Visible Initialization

`ipr_probe_ioa_part2` marks probe done and starts adapter reset/enablement. `ipr_alloc_cmd_blks` partitions command IDs across HRRQs: HRRQ 0 owns internal commands when multiple HRRQs are enabled, and other HRRQs share base command capacity. Each command block is dma-pool allocated, pre-fills IOARCB host response handle, IOADL/IOASA DMA addresses, command index, sense buffer DMA, HRRQ id, and starts on its HRRQ free list. `ipr_alloc_mem` creates resource entries, VPD/control DMA memory, command blocks, HRRQs, config table, HCAMs, and trace buffer. `ipr_init_ioa_cfg` seeds lists, work items, wait queues, host geometry, max devices/config table size, bus attributes, labels, and HRRQ locks.

## State And Data Structures

- `struct ipr_ioa_cfg`: central per-adapter state. This chunk mutates flags for reset/reload, bringdown, unit-check, dump, scan, hard/warm reset, dual RAID, SIS64, config lock, probe done, SCSI block/unblock, plus `reset_retries`, `errors_logged`, `doorbell`, `sdt_state`, `ucode_sglist`, `reset_cmd`, `reset` job pointer, HRRQ count/index, and DMA/control pointers.
- `struct ipr_hrr_queue`: per-response-queue state. It owns host RRQ DMA memory, current/end/toggle pointers, free/pending command lists, lock selection, command id range, interrupt/command/dead/removing flags, and optional irq_poll state.
- `struct ipr_cmnd`: DMA-visible IOARCB/IOADL/IOASA plus software linkage, timer, work item, command callbacks (`fast_done`, `done`, `job_step`, `job_step_failed`), SCSI command pointer, embedded sense buffer, sibling link for abort escalation, and a union for shutdown type/HCAM/resource/sdev/time scratch.
- `struct ipr_resource_entry`: maintained in free/used lists. Visible fields include resource handle, bus/target/lun, SIS64 generated resource path/device id/LUN, inquiry data, type/flags/qmodel, `sdev`, add/remove flags, raw mode, ERP flags, reset flags, and sync-complete requirement. The full struct definition is in `ipr.h`, not this chunk.
- HCAM lists: `hostrcb_free_q`, `hostrcb_pending_q`, and `hostrcb_report_q` manage async buffers. A shortage can reclaim old report buffers.
- Dump state: `sdt_state` drives reset-worker interaction. `dump_timeout` distinguishes natural dump completion from timer-forced abort.
- Bitmaps: SIS64 target, array, and VSET IDs are allocated/cleared as resource entries appear/disappear or SCSI targets are destroyed.

## Dependencies

- Linux SCSI mid-layer: `Scsi_Host`, `scsi_cmnd`, `scsi_device`, `scsi_target`, `scsi_done`, `scsi_add_device`, `scsi_remove_device`, `scsi_block_requests`, `scsi_unblock_requests`, `scsi_report_bus_reset`, queue depth, queue limits, sense buffers, and error-handler return codes.
- Linux PCI and EEH/error recovery: `pci_dev`, config-space access, PCI command/BIST registers, PCI state save/restore, PCIe warm reset, `pci_channel_offline`, PCI error handler results, IRQ vectors, and DMA masks implied by later probe code.
- DMA and memory APIs: coherent DMA for config/VPD/HCAM/HRRQ, dma pool for command blocks, streaming DMA for SCSI SG and firmware SG, page/vmalloc dump storage, `sgl_alloc_order`, and endian conversion helpers.
- Kernel concurrency primitives: spinlocks, timers, completions, wait queues, workqueues, krefs, irq_poll, barriers (`wmb`), and capability checks for sysfs control paths.
- Hardware contract from `ipr.h`: IOASC values, register offsets, interrupt bits, IOARCB/IOASA layouts, config-table layouts, HCAM overlays, SDT dump formats, mode/inquiry pages, resource type constants, and queue response handle encoding.
- Optional build configuration: trace sysfs requires `CONFIG_SCSI_IPR_TRACE`; dump sysfs and dump capture require `CONFIG_SCSI_IPR_DUMP`.

## Risks And Edge Cases

- Locking is intricate. HRRQ 0 uses `host_lock`; secondary HRRQs use per-HRRQ locks. Several paths acquire host lock plus `_lock`, while interrupt and wait paths move commands between lists and call completions. Any future edits must preserve lock ordering and avoid calling sleeping APIs while holding spinlocks.
- Reset nesting is deliberately supported but fragile. `reset_cmd` identity checks, `sdt_state` transitions, command list moves, retry limits, and timer callbacks all interact. A stale timer or a command requeued to the wrong list can double-complete or leak a command block.
- `ipr_process_hrrq` trusts adapter response handles after min/max validation and moves commands to doneq before timer deletion. Invalid response handles trigger adapter reset; malformed adapter behavior can cause broad I/O failure.
- Dump handling can allocate many pages and copies adapter-supplied SDT lengths. The code clamps against max dump size and per-page limits, but partial dumps produce qualified success and require careful sysfs reader offset math.
- HCAM reclamation from `hostrcb_report_q` prevents starvation but can discard unread async error reports. The sysfs async log is a single-queue consumer model.
- Firmware update path trusts firmware header length enough to compute `src` and `dnld_size` after `request_firmware`; malformed firmware metadata could produce negative/invalid sizes if not validated elsewhere.
- `ipr_get_free_hostrcb` assumes at least one buffer exists either in free or report queues; if both were empty due to corruption, `list_del_init` would dereference NULL.
- `ipr_check_term_power` and `ipr_modify_ioafp_mode_page_28` assume page 28 exists after preceding mode sense succeeds. Failure fallback skips unsupported page 28 only for specific invalid-request IOASC; unexpected short/malformed mode data would be risky.
- Several sysfs stores use `simple_strtoul`/`strlen(buf)` and do minimal range checking. `iopoll_weight` is stricter; `log_level` and raw mode are not clamped to documented logical ranges here.
- SIS32 and SIS64 split paths carry different DMA address widths, IOADL formats, config-table identity rules, and dump mechanisms. Changes to common helpers need both hardware formats considered.
- The chunk ends at line 9237 inside `ipr_wait_for_pci_err_recovery`; its final wait condition, timeout handling, and callers are outside this chunk.

## Unresolved Cross-Chunk References

- Probe completion and IRQ setup after line 9237: helpers such as `name_msi_vectors`, `ipr_request_other_msi_irqs`, `ipr_test_intr`, `ipr_test_msi`, and `ipr_probe_ioa` begin after this chunk and are required to understand how `nvectors`, HRRQ count, IRQ handlers, DMA masks, BAR mappings, and `needs_hard_reset` are established.
- Removal/shutdown/module lifecycle after this chunk: `ipr_initiate_ioa_bringdown`, `__ipr_remove`, `ipr_remove`, `ipr_probe`, `ipr_shutdown`, PCI ID table, `ipr_driver`, reboot notifier, `ipr_init`, and `ipr_exit` determine cleanup ordering and global list use.
- `ipr_wait_for_pci_err_recovery` is incomplete in this chunk; later lines decide how probe waits on `eeh_wait_q` and handles offline PCI channels.
- The full definitions of `struct ipr_resource_entry`, HCAM overlays, SDT structs, mode pages, and inquiry pages live in `sources/linux/drivers/scsi/ipr.h`; this chunk depends heavily on those layouts but does not define them.
- The code references later or external macro helpers such as `for_each_hrrq`, `kzalloc_obj`, `kzalloc_objs`, `IPR_GET_RES_PHYS_LOC`, and many hardware constants from `ipr.h` or kernel headers.
- The actual PCI driver error-handler table using the visible EEH callbacks is outside this range, so registration-time guarantees for callback ordering are unresolved here.

## Research Notes

This chunk is a complete behavioral core for the driver. The most important mental model is that normal SCSI I/O, internal commands, async HCAMs, reset jobs, and firmware/dump actions all share the same DMA-backed command pool and HRRQ completion mechanism. The adapter reset state machine is the central recovery path: many independent events, including command timeouts, unit checks, PCI errors, sysfs resets, firmware update, diagnostics, and SCSI EH host reset, converge into `ipr_initiate_ioa_reset` and finish by rebuilding resource state and reissuing async HCAMs.
