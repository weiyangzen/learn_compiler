# Chunk Research: chunk_6ef2f447ebed_0002

Source path: `sources/linux/drivers/ufs/core/ufshcd.c`
Line range: 9439-11498

## Scope

This chunk covers the tail end of UFS core initialization and teardown logic. It includes asynchronous device scanning, SCSI host template wiring, regulator and clock setup helpers, host-controller power-up/power-down, device/link power-state transitions, runtime/system suspend and resume callbacks, shutdown and remove paths, SCSI host allocation, MCQ/SDB host registration, the main `ufshcd_init()` bring-up sequence, suspend-prepare coordination, WLUN driver registration, compile-time UPIU/request-header layout checks, and module init/exit metadata.

The range starts immediately after the documentation comment for `ufshcd_async_scan()`, so the complete function body is visible but the opening comment text is not. The range ends at module metadata for the generic UFS host controller core.

## APIs And Entry Points

### SCSI and WLUN integration

- `ufshcd_async_scan(data, cookie)` resumes initialization after `ufshcd_init()`: it serializes with `host_sem`, calls `ufshcd_probe_hba(hba, true)`, processes the probe result, adds logical units through `ufshcd_add_lus()`, then releases the runtime PM reference acquired earlier by `ufshcd_init()`.
- `ufshcd_eh_timed_out(scmd)` is the SCSI timeout callback. During normal operation it returns `SCSI_EH_NOT_HANDLED`; during system suspend it performs `ufshcd_link_recovery()` directly to avoid deadlock between START STOP UNIT power-mode changes and SCSI error handling.
- `ufshcd_driver_template` defines the generic `scsi_host_template`: queueing, polling, reserved-command support, device init/configure/destroy hooks, queue-depth changes, abort/device reset/host reset handlers, timeout handler, scatter-gather limits, reserved command count, host tagset use, and sysfs groups.
- `ufshcd_wl_probe()` accepts only the UFS device WLUN, initializes block runtime PM for its queue, sets zero autosuspend delay, and allows PM.
- `ufshcd_wl_remove()` forbids runtime PM for the WLUN device.
- `ufs_dev_wlun_template` registers a `scsi_driver` named `ufs_device_wlun` with probe/remove/shutdown and PM callbacks.

### Exported host lifecycle APIs

- `ufshcd_get_vreg(dev, vreg)` obtains a named regulator with `devm_regulator_get()` and is exported GPL.
- `ufshcd_remove(hba)` removes hwmon, BSG, RPMB, sysfs nodes, delayed work, TMF queues/tag sets, SCSI host registration, interrupts, HBA hardware, and host power/resources. It is exported GPL.
- `ufshcd_alloc_host(dev, hba_handle)` allocates a `Scsi_Host` with private `struct ufs_hba`, registers a devres cleanup action, initializes basic HBA defaults, and returns the HBA pointer. It is exported.
- `ufshcd_init(hba, mmio_base, irq)` is the main controller initialization entry point and is exported GPL.
- `ufshcd_resume_complete(dev)`, `__ufshcd_suspend_prepare(dev, rpm_ok_for_spm)`, and `ufshcd_suspend_prepare(dev)` coordinate runtime-PM references around system suspend and are exported.
- Under PM configuration, `ufshcd_system_suspend()`, `ufshcd_system_resume()`, `ufshcd_system_freeze()`, `ufshcd_system_restore()`, `ufshcd_system_thaw()`, `ufshcd_runtime_suspend()`, and `ufshcd_runtime_resume()` are exported controller PM callbacks.

### Local resource helpers

- Regulator helpers: `ufshcd_config_vreg_load()`, `ufshcd_config_vreg_lpm()`, `ufshcd_config_vreg_hpm()`, `ufshcd_config_vreg()`, `ufshcd_enable_vreg()`, `ufshcd_disable_vreg()`, `ufshcd_setup_vreg()`, `ufshcd_setup_hba_vreg()`, `ufshcd_init_vreg()`, and `ufshcd_init_hba_vreg()`.
- Clock helpers: `ufshcd_setup_clocks()`, `ufshcd_parse_ref_clk_property()`, and `ufshcd_init_clocks()`.
- Variant hooks: `ufshcd_variant_hba_init()` and `ufshcd_variant_hba_exit()` wrap `hba->vops`.
- Host power helpers: `ufshcd_hba_init()` and `ufshcd_hba_exit()`.
- Device/link PM helpers: `ufshcd_execute_start_stop()`, `ufshcd_set_dev_pwr_mode()`, `ufshcd_link_state_transition()`, `ufshcd_vreg_set_lpm()`, `ufshcd_vreg_set_hpm()`, `ufshcd_hba_vreg_set_lpm()`, and `ufshcd_hba_vreg_set_hpm()`.
- WLUN PM core helpers: `__ufshcd_wl_suspend()` and `__ufshcd_wl_resume()`.
- DMA and host registration helpers: `ufshcd_set_dma_mask()`, `ufshcd_devres_release()`, `ufshcd_queue_tmf()`, `ufshcd_tmf_ops`, and `ufshcd_add_scsi_host()`.
- Module init helpers: `ufshcd_check_header_layout()`, `ufshcd_core_init()`, and `ufshcd_core_exit()`.

## Control Flow

### Initialization path

`ufshcd_alloc_host()` first creates the SCSI host and establishes minimal HBA state: `host`, `dev`, invalid reference-clock frequency, NOP timeout, SG-entry size, clock-list head, and `outstanding_lock`.

`ufshcd_init()` then performs the full bring-up:

1. Stores `hba` in device driver data before registering callbacks that use `dev_get_drvdata()`.
2. Validates and stores MMIO base and IRQ, assigns default variant parameters, initializes clock-gating and PM-QoS synchronization state, default runtime/system PM levels, and default VCC-off delay.
3. Calls `ufshcd_hba_init()`, which initializes HBA regulator, enables HBA power, initializes clocks, resolves reference-clock frequency, enables clocks, initializes and enables UFS device regulators, runs variant init, initializes debugfs/fault injection, and marks `is_powered`.
4. Reads controller capabilities, version, interrupt mask, DMA mask, allocates host memory, configures LRB memory, and populates SCSI host queue limits.
5. Creates the error-handler workqueue, initializes work items, semaphores, mutexes, write-booster mutex, clock scaling lock, clock gating, and clock scaling.
6. Clears pending interrupts, disables interrupt delivery, registers the threaded IRQ, resets the attached device, initializes crypto, and enables the HBA.
7. Initializes delayed work, default auto-hibern8 timer, adds the SCSI host through `ufshcd_add_scsi_host()`, and takes a runtime PM reference to block autosuspend until async scan completes.
8. Assumes the device was not exclusively pre-boot suspended, marks the UFS device active, starts the link, optionally configures MCQ, skips or performs physical/device initialization, processes probe result, adds sysfs nodes, records the DME QoS sysfs dirent, schedules `ufshcd_async_scan()`, enables async suspend, initializes PM QoS, and returns.

Failure paths in `ufshcd_init()` funnel to `out_disable`, mark IRQ disabled, call `ufshcd_hba_exit()`, and normalize positive errors to `-EIO`.

`ufshcd_async_scan()` later repeats HBA/device probing under `host_sem`, calls `ufshcd_add_lus()` on success, and drops the runtime PM hold from `ufshcd_init()`.

### SCSI host registration

`ufshcd_add_scsi_host()` requires `host->can_queue` and `host->cmd_per_lun` to be initialized. If MCQ is supported it enables MCQ and tries `ufshcd_alloc_mcq()`. Allocation failure downgrades to SDB mode by disabling MCQ, clearing global `use_mcq_mode`, and continuing. If MCQ is unavailable and legacy single-doorbell mode is unsupported, initialization fails. After `scsi_add_host()`, it creates a minimal blk-mq tag set and queue for task-management functions. `ufshcd_queue_tmf()` is intentionally unusable and warns if invoked; the queue exists to satisfy blk-mq allocation requirements.

### Runtime and system PM

`__ufshcd_wl_suspend()` maps the requested PM operation to a target UFS device power mode and UIC link state. Runtime/system PM use `rpm_lvl` or `spm_lvl`; shutdown forces `UFS_POWERDOWN_PWR_MODE` and `UIC_LINK_OFF_STATE`.

The suspend flow:

1. Marks `pm_op_in_progress`, holds the host, marks clock gating suspended, and suspends clock scaling if supported.
2. If the requested state is fully active, disables auto BKOPS, flushes exception-event work, and runs vendor POST suspend.
3. If the device/link are already at target states, jumps to re-enable scaling.
4. Requires both device and link to be active before low-power transition. If not active, it triggers or waits for error recovery and returns `-EBUSY`.
5. For runtime PM, either allows BKOPS during suspend or disables auto BKOPS, then marks `b_rpm_dev_flush_capable` when active device power must be retained for BKOPS or Write Booster flush during Hibern8/auto-Hibern8.
6. Flushes exception-event work, cancels RTC update work, invokes vendor PRE suspend, optionally sends START STOP UNIT through `ufshcd_set_dev_pwr_mode()`, and transitions the link with `ufshcd_link_state_transition()`.
7. Runs vendor POST suspend, or on failure tries to restore link/device active state, re-enable clock scaling, clear flush-capable state, update event history, release the hold, and clear `pm_op_in_progress`.

`__ufshcd_wl_resume()` runs vendor resume, exits Hibern8 or performs reset-and-restore for link-off state, restores active device power with START STOP UNIT if needed, updates timestamp/RTC work, manages auto BKOPS, restores exception-event control, re-enables clock scaling, cancels RPM flush recheck, configures auto-Hibern8, and clears PM state. Error recovery tries to restore the old link state and calls vendor suspend callbacks to unwind.

`ufshcd_wl_suspend()` and `ufshcd_wl_resume()` are WLUN-level system PM callbacks. System suspend takes `host_sem` and sets `system_suspending`; on successful suspend it deliberately leaves `host_sem` held until WLUN resume clears `system_suspending` and releases it. Runtime WLUN callbacks just call the internal suspend/resume helpers and trace timing/state.

Controller-level `ufshcd_suspend()` disables IRQs, disables clocks, updates clock-gating state, sets UFS rails and HBA rail to low-power mode where possible, and updates PM QoS. `ufshcd_resume()` reverses that order by enabling HBA rail, UFS rails, clocks, and IRQs.

### Shutdown, remove, and hibernate restore

`ufshcd_wl_shutdown()` sets `shutting_down`, forces runtime resume, quiesces the WLUN, marks other SCSI devices offline, runs shutdown suspend, then fully suspends controller resources if the device is powered off and the link is off. It finally clears `is_powered`.

`ufshcd_remove()` obtains a runtime PM reference if the WLUN exists, removes ancillary interfaces, cancels work, tears down TMF blk-mq objects, removes the SCSI host, disables interrupts, stops the HBA, and exits HBA resources.

`ufshcd_system_restore()` first resumes normally, then rewrites UTRL and UTMRL base address registers from saved DMA addresses and reads back the last register to order the writes before new commands are queued.

### Module registration

`ufshcd_core_init()` validates compile-time header layout assumptions, initializes UFS debugfs, and registers the WLUN SCSI driver. If SCSI driver registration fails, it exits debugfs. `ufshcd_core_exit()` exits debugfs and unregisters the WLUN driver. The module declares a soft dependency on `governor_simpleondemand`.

## State And Data Effects

- `ufs_hba_vps` provides default variant parameters: HBA enable delay, Write Booster flush threshold, devfreq polling/status callbacks, and simple-ondemand thresholds.
- `ufshcd_setup_clocks()` mutates each `ufs_clk_info.enabled`, possibly changes `hba->clk_gating.state` to `CLKS_ON`, emits clock-gating traces, calls variant clock hooks, and updates PM QoS if clock scaling is unsupported.
- `ufshcd_init_clocks()` populates `clki->clk`, parses `ref_clk`, sets clock rates to `max_freq`, stores `curr_freq`, and optionally sets the highest OPP rate.
- Regulator helpers mutate `ufs_vreg.reg` and `ufs_vreg.enabled`, set regulator load in microamps, enable/disable regulators, and honor `always_on`.
- `ufshcd_hba_init()` and `ufshcd_hba_exit()` own `hba->is_powered` and the ordered lifetime of PM QoS, clock scaling, clock gating, error-handler workqueue, debugfs, variant state, regulators, clocks, HBA regulator, device descriptor, and `dme_qos_sysfs_handle`.
- `ufshcd_set_dev_pwr_mode()` obtains the device WLUN under `host_lock`, sets `host->eh_noresume` while sending START STOP UNIT with `BLK_MQ_REQ_PM`, updates `hba->curr_dev_pwr_mode` on success, and prints sense data on positive SCSI results.
- `ufshcd_link_state_transition()` mutates `hba->uic_link_state` indirectly through `ufshcd_set_link_hibern8()` or `ufshcd_set_link_off()` and may stop the HBA when transitioning link off.
- `ufshcd_vreg_set_lpm()` and `ufshcd_vreg_set_hpm()` apply power-rail policy based on device power state, link state, LU power-on write-protect, quirks, and Write Booster/BKOPS-related retention needs.
- PM flows mutate `pm_op_in_progress`, `clk_gating.is_suspended`, `dev_info.b_rpm_dev_flush_capable`, `is_sys_suspended`, `system_suspending`, `complete_put`, and `shutting_down`; they schedule/cancel `rpm_dev_flush_recheck_work` and `ufs_rtc_update_work`.
- `ufshcd_add_scsi_host()` mutates `mcq_enabled` through MCQ helpers, may globally set `use_mcq_mode = false`, sets `scsi_host_added`, initializes `tmf_tag_set`, `tmf_queue`, and allocates `tmf_rqs`.
- `ufshcd_init()` initializes many persistent HBA fields: `mmio_base`, `irq`, `vps`, PM levels, delays, capabilities, UFS version, interrupt mask, SCSI host queue limits, work items, synchronization primitives, IRQ state, auto-Hibern8 timer, UFS device/link state, `ufshcd_state`, sysfs handles, and PM QoS.
- `ufshcd_check_header_layout()` has no runtime state effect in successful builds; it creates build-time assertions about packed bitfield byte layout for `request_desc_header` and `utp_upiu_header`.

## Dependencies

This chunk depends on kernel subsystems and UFS-core helpers defined outside the range:

- Linux SCSI mid-layer: `Scsi_Host`, `scsi_host_template`, `scsi_cmnd`, `scsi_device`, `scsi_execute_cmd()`, SCSI EH callbacks, device states, `scsi_add_host()`, `scsi_remove_host()`, `scsi_register_driver()`, and WLUN device handling.
- Block layer and blk-mq: reserved command handling, polling, request queues, `blk_mq_tag_set`, `blk_mq_alloc_tag_set()`, `blk_mq_alloc_queue()`, and queue runtime PM.
- Runtime/system PM: `pm_runtime_*`, `dev_pm_ops`, suspend/restore callbacks, async suspend, device power locks, and resume-complete sequencing.
- Regulator, clock, OPP, DMA, IRQ, workqueue, sysfs, debugfs, fault-injection, hwmon, BSG, RPMB, crypto, and tracepoint APIs.
- UFS state helpers outside this range: device/link state predicates and setters, BKOPS, Write Booster, auto-Hibern8, clock gating/scaling, PM QoS, host reset/restore, link startup, HBA enable/stop, descriptor/device-parameter initialization, exception-event handling, RTC work, MCQ allocation/configuration, and error recovery.
- Variant-operation hooks in `hba->vops`: clock setup, init/exit, suspend/resume, DMA mask selection, and any platform-specific behavior.
- Data structure definitions for `struct ufs_hba`, `struct ufs_vreg`, `struct ufs_clk_info`, `struct request_desc_header`, `struct utp_upiu_header`, UFS enums, PM levels, link states, UFSHCI registers, and quirks/capability constants.

## Risks And Invariants

- `ufshcd_wl_suspend()` holds `host_sem` across successful system suspend and relies on `ufshcd_wl_resume()` to release it. Any new path that returns success after taking `host_sem` must preserve that handoff.
- `ufshcd_eh_timed_out()` assumes that during system suspend there are no outstanding TMFs and the only pending command is START STOP UNIT. Violating that assumption could make direct link recovery unsafe.
- Power sequencing is strict. HBA regulator, clocks, UFS device rails, reference-clock delay, VCC-off delay, and link/device states are ordered to satisfy hardware requirements and platform quirks.
- Regulator low-power transitions intentionally ignore some errors while the device is already in a low-power state. That is power-saving policy, but it can hide rail-control failures until resume.
- `ufshcd_setup_clocks()` skips disabling clocks marked `keep_link_active` while the link is active. Incorrect clock metadata can break link retention or prevent power savings.
- Runtime suspend must not put the device to sleep when auto BKOPS or Write Booster flush requires the device to stay active. This is tracked through `b_rpm_dev_flush_capable` and delayed recheck work.
- Transitioning to link-off first enters Hibern8 and then stops the HBA. DeepSleep assumes link-off and may require device reset on unwind/resume.
- START STOP UNIT is sent to `ufs_device_wlun` with `SCMD_FAIL_IF_RECOVERING` and `eh_noresume` set. Error paths convert positive SCSI results to `-EIO` and may trigger UFS error recovery to avoid hung I/O.
- `ufshcd_add_scsi_host()` can downgrade MCQ allocation failure to SDB mode, but if legacy doorbell support is absent initialization must fail. The global `use_mcq_mode` mutation is a broad side effect.
- `ufshcd_init()` schedules async scan only after sysfs nodes and initial probe processing succeed. It also takes a PM reference before the initial link/device probe path and depends on `ufshcd_async_scan()` to drop it.
- `ufshcd_remove()` destroys `tmf_queue` and frees `tmf_tag_set` unconditionally. It assumes these objects have been initialized along all remove paths that call this function.
- `ufshcd_alloc_host()` calls `dev_err(dev, ...)` even when `dev` is `NULL`; whether that is safe depends on `dev_err()` handling a null device pointer in the local kernel configuration.
- `ufshcd_check_header_layout()` is skipped for GCC before version 10 because older compilers cannot constant-fold sub-byte bitfields. Layout assumptions therefore are not compile-time-checked for those compilers.
- Error unwinding in `__ufshcd_wl_suspend()` and `__ufshcd_wl_resume()` is intentionally best-effort. Failed restore paths may leave state recovery to later error handling.

## Unresolved Cross-Chunk References

- The documentation comment before `ufshcd_async_scan()` begins before line 9439, so the full docstring for that function is outside this chunk.
- `ufshcd_toggle_vreg()` is used heavily but not defined in this range; exact enable/disable dispatch behavior must be resolved in an earlier chunk.
- Most SCSI callbacks named in `ufshcd_driver_template` are defined outside this range, including queueing, polling, abort/reset handlers, device configuration, and clock-scaling devfreq callbacks.
- The UFS state-machine helpers used here, including device/link predicates and setters, BKOPS, Write Booster, auto-Hibern8, error recovery, reset/restore, link startup, probe processing, and logical-unit addition, are outside this chunk.
- The `struct ufs_hba` layout and fields mutated here are declared outside this source range, so ownership and locking requirements for fields like `rpm_lvl`, `spm_lvl`, `is_powered`, `complete_put`, `system_suspending`, `clk_gating`, and `dev_info` need header/adjacent-source context.
- `ufshcd_hba_capabilities()`, memory allocation/configuration, crypto initialization, MCQ support/allocation/configuration, and host controller enable behavior are cross-chunk dependencies of `ufshcd_init()`.
- The PM callback registration for the controller device itself is not visible here; this chunk only defines/export callbacks and registers the WLUN SCSI driver.
- Module users and platform-specific UFS host drivers that call `ufshcd_alloc_host()`, `ufshcd_init()`, `ufshcd_remove()`, and the exported PM helpers are outside this chunk.
