# Chunk Research: chunk_9a43dfe8a4c3_0002

Source path: `sources/linux/drivers/scsi/ipr.c`
Line range: 9238-10096

## Scope

This chunk is the final lifecycle and registration section of the IBM Power RAID SCSI adapter driver. It begins in the tail of `ipr_wait_for_pci_err_recovery()`, then defines MSI/MSI-X vector setup helpers, the first-stage PCI/SCSI adapter probe, adapter bringdown/removal/shutdown paths, the supported PCI ID table, PCI error-handler and PCI driver registration objects, a reboot notifier that sends shutdown-prepare IOA commands, and the module init/exit functions.

The code is not a standalone subsystem. It ties together earlier reset, interrupt, allocation, SCSI host, sysfs, PCI error-recovery, and IOA command helpers. The chunk owns the high-level sequencing around those helpers: claiming PCI resources, mapping registers, selecting interrupt mode, allocating adapter memory, registering with the SCSI mid-layer, exposing sysfs files, tearing everything down, and registering/unregistering the module's PCI driver and reboot notifier.

## APIs And Entry Points

- `name_msi_vectors(struct ipr_ioa_cfg *ioa_cfg)` fills `ioa_cfg->vectors_info[i].desc` with per-vector names of the form `host<host_no>-<vector>`.
- `ipr_request_other_msi_irqs(struct ipr_ioa_cfg *ioa_cfg, struct pci_dev *pdev)` requests MSI/MSI-X vectors 1 through `nvectors - 1` using `ipr_isr_mhrrq` and `&ioa_cfg->hrrq[i]` as the IRQ cookie; on failure it frees previously requested secondary vectors.
- `ipr_test_intr(int irq, void *devp)` is a temporary IRQ handler for MSI testing. It sets `ioa_cfg->msi_received`, wakes `msi_wait_q`, and returns `IRQ_HANDLED`.
- `ipr_test_msi(struct ipr_ioa_cfg *ioa_cfg, struct pci_dev *pdev)` installs `ipr_test_intr` on vector 0, triggers an IO debug acknowledge interrupt via MMIO, waits up to `HZ`, and returns `0`, `-EOPNOTSUPP`, or a `request_irq()` error.
- `ipr_probe_ioa(struct pci_dev *pdev, const struct pci_device_id *dev_id)` is the first-stage adapter probe. It allocates `Scsi_Host`/`ipr_ioa_cfg`, finds chip metadata, claims and maps BAR0, sets DMA masks, allocates IRQ vectors, tests MSI, allocates driver DMA memory, saves PCI state, installs real IRQ handlers, selects reset method, and links the adapter into the global `ipr_ioa_head`.
- `ipr_initiate_ioa_bringdown(struct ipr_ioa_cfg *ioa_cfg, enum ipr_shutdown_type shutdown_type)` marks dump/reset state for shutdown and delegates to `ipr_initiate_ioa_reset()`.
- `__ipr_remove(struct pci_dev *pdev)` is the shared internal removal path. It waits for active reset/reload, marks HRRQs as removing, initiates normal bringdown, flushes work, removes the adapter from `ipr_ioa_head`, restores dump state if needed, and frees all resources.
- `ipr_remove(struct pci_dev *pdev)` is the PCI hot-remove callback. It removes trace/dump/async-error sysfs files, removes the SCSI host, then calls `__ipr_remove()`.
- `ipr_probe(struct pci_dev *pdev, const struct pci_device_id *dev_id)` is the PCI probe callback exposed through `struct pci_driver`. It calls `ipr_probe_ioa()`, starts second-stage IOA reset via `ipr_probe_ioa_part2()`, adds the SCSI host, creates sysfs files, enables scanning, initializes `irq_poll` for secondary HRRQs when applicable, and calls `scsi_scan_host()`.
- `ipr_shutdown(struct pci_dev *pdev)` is the PCI shutdown callback. It disables polling, waits out reset/reload, chooses normal or fast-reboot quiesce shutdown, initiates bringdown, waits for completion, and for SIS64 fast reboot frees IRQs and disables the PCI device.
- `ipr_halt_done(struct ipr_cmnd *ipr_cmd)` returns a shutdown-prepare command to its HRRQ free queue.
- `ipr_halt(struct notifier_block *nb, ulong event, void *buf)` is the reboot notifier callback. For restart/halt/poweroff events, it walks all adapters and, when commands are allowed, sends an `IPR_IOA_SHUTDOWN` command with `IPR_SHUTDOWN_PREPARE_FOR_NORMAL`.
- `ipr_init()` registers the reboot notifier and PCI driver; `ipr_exit()` unregisters both. `module_init()` and `module_exit()` bind those functions to module load/unload.
- Static data exported to kernel registration paths includes `ipr_pci_table`, `ipr_err_handler`, `ipr_driver`, and `ipr_notifier`.

## Control Flow

Probe starts at `ipr_probe()`. The first phase, `ipr_probe_ioa()`, allocates a SCSI host with driver-private `struct ipr_ioa_cfg`, zeroes it, resolves chip information from `dev_id`, derives SIS32/SIS64 settings and timeouts, and initializes base fields through `ipr_init_ioa_cfg()`. It then claims BAR regions, enables the PCI device, maps BAR0, initializes register pointers, sets an appropriate DMA mask, writes the PCI cache-line size, and performs a read plus `ipr_wait_for_pci_err_recovery()` to handle EEH/offline channel recovery.

Interrupt setup is staged. `pci_alloc_irq_vectors()` asks for between 1 and `ipr_number_of_msix` vectors with INTx always allowed and MSI/MSI-X only when the chip supports MSI. If INTx is selected, `clear_isr` is forced. If MSI/MSI-X is selected, `ipr_test_msi()` temporarily requests vector 0 and verifies that the adapter can deliver the test interrupt. `-EOPNOTSUPP` is treated as a nonfatal fallback: the allocated vectors are freed, `nvectors` becomes 1, and legacy interrupt clearing is enabled. Other MSI-test errors unwind probe.

After vector selection, `hrrq_num` is limited by allocated vector count, online CPU count, and `IPR_MAX_HRRQ_NUM`. The probe saves and sets PCI-X command register state, allocates adapter memory through `ipr_alloc_mem()`, saves PCI configuration state for future resets, inspects interrupt/status registers to decide whether a hard reset or unit-check handling is needed, masks and clears interrupts under `host_lock`, and requests the real IRQ handlers. Vector 0 uses `ipr_isr`; secondary MSI/MSI-X vectors use `ipr_isr_mhrrq`. Legacy INTx uses shared `pdev->irq` with `ipr_isr`.

The first-stage probe then chooses the reset implementation. Adapters flagged by `IPR_USE_PCI_WARM_RESET`, or first-revision `PCI_DEVICE_ID_IBM_OBSIDIAN_E`, use warm slot reset via `ipr_reset_slot_reset` and require an ordered reset workqueue. Other adapters use `ipr_reset_start_bist`. Successful adapters are inserted into the global `ipr_ioa_head` under `ipr_driver_lock`.

The second phase in `ipr_probe()` calls `ipr_probe_ioa_part2()`, which is defined before this chunk and starts initial IOA reset/enabling. Only after that does the code register with the SCSI mid-layer using `scsi_add_host()`, create trace, async error-log, and dump sysfs files, enable scanning, schedule the worker, initialize polling on secondary HRRQs for SIS64 multi-vector adapters, and call `scsi_scan_host()`. Each failure after `ipr_probe_ioa()` unwinds the subset already created and then calls `__ipr_remove()`.

Removal reverses the lifecycle. `ipr_remove()` removes sysfs files and the SCSI host first, preventing new user/SCSI activity, then `__ipr_remove()` waits for any reset/reload to finish. It sets `removing_ioa` on all active HRRQs under their locks, executes a write memory barrier, starts normal IOA bringdown, waits for reset/reload completion, flushes regular and reset work, detaches the adapter from `ipr_ioa_head`, and calls `ipr_free_all_resources()`.

Shutdown is similar to remove but tailored for system shutdown/reboot. `ipr_shutdown()` disables polling on secondary queues, waits out reset/reload, chooses `IPR_SHUTDOWN_QUIESCE` for SIS64 fast reboot when `ipr_fast_reboot` and `SYSTEM_RESTART` are active, otherwise uses `IPR_SHUTDOWN_NORMAL`, initiates bringdown, waits for completion, and for that fast-reboot path releases IRQs and disables the PCI device.

The reboot notifier runs before or during system restart/halt/poweroff. `ipr_halt()` holds `ipr_driver_lock`, iterates `ipr_ioa_head`, and for each eligible adapter sends a best-effort shutdown-prepare IOA command under `host_lock`. It skips unsupported notifier events, adapters whose initial HRRQ does not allow commands, and SIS64 adapters on fast reboot.

## State And Data Effects

- `ioa_cfg->vectors_info[*].desc`, `nvectors`, `hrrq_num`, `iopoll_weight`, `msi_received`, `clear_isr`, and HRRQ IRQ/polling fields are configured by the interrupt setup path.
- `ioa_cfg->sis64`, `chip_cfg`, `ipr_chip`, `max_cmds`, `transop_timeout`, `revid`, `hdw_dma_regs`, `hdw_dma_regs_pci`, `ioa_mailbox`, and `regs` are initialized during first-stage probe from PCI ID, chip tables, BAR mapping, and register offsets.
- `ioa_cfg->needs_hard_reset`, `needs_warm_reset`, `ioa_unit_checked`, and `reset` are set based on adapter status registers, boot `reset_devices`, PCI ID driver flags, and revision-specific quirks.
- `ioa_cfg->in_ioa_bringdown`, `reset_retries`, and `sdt_state` are modified when bringdown starts. `WAIT_FOR_DUMP` is temporarily converted to `ABORT_DUMP` and restored in `__ipr_remove()` if still in that state.
- `ioa_cfg->hrrq[i].removing_ioa` is set during removal, while `irq_poll` instances for HRRQs 1..`hrrq_num - 1` are initialized during probe and disabled during shutdown.
- The global `ipr_ioa_head` list is appended to at the end of `ipr_probe_ioa()` and deleted in `__ipr_remove()`, always under `ipr_driver_lock`. `ipr_halt()` reads the same list under that lock.
- PCI/device state changes include requesting/releasing regions, enabling/disabling the device, setting bus master, saving/restoring PCI config state indirectly through reset paths, allocating/freeing IRQ vectors, requesting/freeing IRQs, mapping/unmapping BAR0, setting DMA masks, and writing the cache-line-size config byte.
- Hardware MMIO side effects include masking/clearing interrupts, issuing an IO debug acknowledge to test MSI, reading interrupt/uproc status to classify reset needs, and sending IOA shutdown commands in shutdown and reboot-notifier paths.
- SCSI/sysfs state changes include `scsi_add_host()`, `scsi_remove_host()`, `scsi_scan_host()`, and creation/removal of trace, dump, and async error-log sysfs files under the SCSI host kobject.

## Dependencies

- Linux PCI APIs: `pci_request_regions()`, `pci_enable_device()`, `pci_ioremap_bar()`, `pci_alloc_irq_vectors()`, `pci_irq_vector()`, `pci_free_irq_vectors()`, `pci_set_master()`, `pci_channel_offline()`, `pci_save_state()`, `pci_disable_device()`, `pci_release_regions()`, `pci_register_driver()`, `pci_unregister_driver()`, and PCI error-handler registration.
- Linux IRQ APIs: `request_irq()`, `free_irq()`, MSI/MSI-X state fields on `struct pci_dev`, `IRQF_SHARED`, and `irq_poll_init()`/`irq_poll_disable()`.
- Linux SCSI APIs: `scsi_host_alloc()`, `scsi_host_put()`, `scsi_add_host()`, `scsi_remove_host()`, `scsi_scan_host()`, and the earlier `driver_template`.
- Linux synchronization/work APIs: spin locks, wait queues, `wait_event()`/`wait_event_timeout()`, `wake_up()`, `wmb()`, `schedule_work()`, `flush_work()`, ordered workqueues, and reboot notifiers.
- Earlier local helpers used but not defined in this chunk include `ipr_wait_for_pci_err_recovery()` beginning just before the chunk, `ipr_get_chip_info()`, `ipr_init_ioa_cfg()`, `ipr_init_regs()`, `ipr_mask_and_clear_interrupts()`, `ipr_save_pcix_cmd_reg()`, `ipr_set_pcix_cmd_reg()`, `ipr_alloc_mem()`, `ipr_free_mem()`, `ipr_free_irqs()`, `ipr_free_all_resources()`, `ipr_probe_ioa_part2()`, reset functions, interrupt handlers, `ipr_iopoll()`, sysfs trace/dump helpers, `ipr_get_free_ipr_cmnd()`, `ipr_do_req()`, and `ipr_timeout()`.
- Core data structures come from `ipr.h`: `struct ipr_ioa_cfg`, `struct ipr_hrr_queue`, `struct ipr_chip_t`, `struct ipr_chip_cfg_t`, `struct ipr_interrupts`, `enum ipr_shutdown_type`, and many `IPR_*` constants.
- Global module parameters and tables used here include `ipr_number_of_msix`, `ipr_fast_reboot`, `ipr_transop_timeout`, `ipr_debug`, `ipr_ioa_head`, `ipr_driver_lock`, `ipr_chip`, and `ipr_chip_cfg`.

## Risks And Invariants

- The probe unwind labels are tightly ordered. Cleanup assumes which resources have been acquired: memory allocation failure paths call `ipr_free_mem()` only after `ipr_alloc_mem()`, IRQ vector paths call `pci_free_irq_vectors()` after vector allocation, and BAR mapping is undone only after `pci_ioremap_bar()` succeeds.
- `ipr_request_other_msi_irqs()` frees only secondary vectors already requested on its own failure. If vector 0 was requested before the call, the caller must free vector 0 via later cleanup; `ipr_probe_ioa()` does that through `cleanup_nolog` and later resource freeing.
- MSI fallback after `ipr_test_msi()` frees PCI IRQ vectors and sets `nvectors = 1`, but does not call `pci_alloc_irq_vectors()` again for legacy INTx in this visible code. Correctness depends on kernel PCI IRQ-vector semantics and/or surrounding assumptions that `pci_irq_vector(pdev, 0)`/`pdev->irq` remain usable after this fallback.
- `name_msi_vectors()` passes `sizeof(desc) - 1` to `snprintf()` and then writes a NUL at `strlen(desc)`. This is redundant but keeps the string terminated; it also means the formatted string may use one fewer byte than the buffer could hold.
- Locking order is important: adapter state and HRRQ command/polling flags are protected by `host_lock` and per-HRRQ locks, while global adapter list membership is protected by `ipr_driver_lock`. `ipr_halt()` nests `host_lock` inside `ipr_driver_lock`.
- Waits around `in_reset_reload` intentionally drop `host_lock` before sleeping. Any refactor must preserve that pattern to avoid sleeping while holding the spinlock.
- `wmb()` after setting `removing_ioa` makes removal state visible before bringdown proceeds. This matters because IRQ and completion paths outside the chunk inspect HRRQ flags.
- `__ipr_remove()` reinitializes `used_res_q` after flushing work but before final resource freeing. That can hide pending resource entries from later cleanup code if earlier queues still mattered; the intended invariant appears to be that SCSI host removal and work flushing have stopped users first.
- `ipr_halt()` queues asynchronous shutdown-prepare commands and immediately returns; it does not wait for completions. Its safety depends on the reboot notifier's best-effort semantics and `ipr_halt_done()` returning the command to the free queue if completion occurs.
- The `ipr_pci_table` driver-data flags feed directly into timeout and reset decisions. Adding/removing device IDs or flag bits can alter reset style, shutdown behavior, and timeout length for a hardware family.
- Fast reboot intentionally skips full shutdown for SIS64 in both `ipr_halt()` and `ipr_shutdown()`. That trades adapter quiesce behavior for reboot speed and must stay coordinated with reset/recovery code outside this chunk.

## Unresolved Cross-Chunk References

- The chunk starts at line 9238 inside `ipr_wait_for_pci_err_recovery()`. Its function header and the first half of its EEH/offline-channel wait logic are in the previous chunk.
- PCI error callbacks referenced by `ipr_err_handler` are outside or partly outside this range: `ipr_pci_error_detected()`, `ipr_pci_mmio_enabled()`, and `ipr_pci_slot_reset()` are defined earlier.
- The actual reset state machine called by `ipr_initiate_ioa_bringdown()`, `ipr_probe_ioa_part2()`, and selected `ioa_cfg->reset` handlers is defined earlier and determines when `reset_wait_q` is woken and `in_reset_reload` clears.
- Interrupt handlers `ipr_isr`, `ipr_isr_mhrrq`, and poll handler `ipr_iopoll` are outside the chunk; their expectations for HRRQ cookies, `removing_ioa`, `allow_cmds`, and `clear_isr` are visible only through call sites here.
- Resource allocation/free helpers are defined earlier. This chunk relies on `ipr_alloc_mem()`, `ipr_free_mem()`, `ipr_free_irqs()`, and `ipr_free_all_resources()` to match the acquisition order in `ipr_probe_ioa()` and removal.
- Sysfs trace/dump and async error-log objects are referenced but not defined here: `ipr_trace_attr`, `ipr_dump_attr`, `ipr_ioa_async_err_log`, and their create/remove helpers.
- The SCSI host template `driver_template` and its callbacks are earlier; this chunk only allocates/registers/scans the host.
- `ipr_chip` and `ipr_chip_cfg` tables are earlier, while this chunk's `ipr_pci_table` supplies the PCI match IDs and driver-data flags that must remain consistent with those chip tables.
- Module parameters such as `ipr_number_of_msix`, `ipr_fast_reboot`, `ipr_transop_timeout`, `ipr_debug`, and `reset_devices` are declared outside this range but directly alter control flow in this chunk.
