## `sources/bpf-next/drivers/accel/qaic/qaic_control.c`
- Purpose: implements the QAIC control-plane protocol over the MHI `QAIC_CONTROL` channel, including user `QAIC_MANAGE` ioctl marshalling, wire-format encode/decode, CRC handling, DBC activation/deactivation, and chunked DMA-transfer setup.
- Important symbols/configuration: `MANAGE_MAGIC_NUMBER`, `QAIC_MANAGE_WIRE_MSG_LENGTH`, `QAIC_WRAPPER_MAX_SIZE`, `control_resp_timeout_s`, wire structs (`wire_msg_hdr`, `wire_trans_*`), per-request state (`ioctl_resources`, `dma_xfer`, `xfer_queue_elem`), and CRC hooks (`gen_crc`, `valid_crc`, stub variants).
- Dependencies: heavy coupling to `qaic_data.c` helpers (`enable_dbc`, `disable_dbc`, `release_dbc`, queue element sizes), DRM ioctl entrypoints, MHI queueing APIs, DMA mapping, GUP/scatterlist APIs, and device state/locks in `struct qaic_device`.
- Integration role: translates UAPI management transactions into device wire messages, tracks sequence-numbered control responses, persists activated DBC queue buffers into `qdev->dbc[]`, and sends cleanup/terminate messages on file close.
- Risks: complex lifetime rules around `wrapper_msg`/`wrapper_list` refs, mixed mutex/spinlock/completion flow, partial DMA continuation state (`dma_chunk_id`, `trans_hdr`) across retries, and careful validation needed for user-controlled lengths and GUP-backed DMA.

## `sources/bpf-next/drivers/accel/qaic/qaic_data.c`
- Purpose: implements the datapath/DBC side of QAIC: GEM BO allocation, slicing into DMA requests, queue submission, completion IRQ/poll handling, wait/perf ioctls, and DBC lifecycle.
- Important symbols/configuration: request/response queue formats (`struct dbc_req`, `struct dbc_rsp`), semaphore encoding via `ENCODE_SEM`, queue register offsets (`REQHP_OFF`, `REQTP_OFF`, `RSPHP_OFF`, `RSPTP_OFF`), module params `wait_exec_default_timeout_ms` and `datapath_poll_interval_us`, and BO/slice preparation helpers.
- Dependencies: DRM GEM/PRIME APIs, DMA mapping and SG tables, DBC ownership/state managed by control path, interrupt registration from `qaic_drv.c`, and `set_dbc_state()` sysfs notifications.
- Integration role: allocates host buffers, maps them for device DMA, constructs hardware queue elements from user slice descriptors, pushes work into per-DBC FIFOs, and completes BOs from response queue interrupts.
- Risks: many synchronization domains (`bo->lock`, `dbc->req_lock`, `dbc->xfer_lock`, SRCU channel lock), partial execute path mutates copied request descriptors, request-ID matching assumes no queue corruption, and detach/reset cleanup must preserve GEM refcounts and DMA sync ordering.

## `sources/bpf-next/drivers/accel/qaic/qaic_debugfs.c`
- Purpose: exposes debugfs views for QAIC boot logs and DBC FIFO state, and implements an MHI logging-channel consumer for boot messages.
- Important symbols/configuration: bootlog pool/page sizes (`BOOTLOG_POOL_SIZE`, `BOOTLOG_MSG_SIZE`), per-device bootlog page list, debugfs files `bootlog`, `fifo_size`, `queued`, and MHI driver `qaic_bootlog_mhi_driver`.
- Dependencies: debugfs/seq_file, `qaic_data_get_fifo_info()`, MHI `QAIC_LOGGING` channel, workqueue-driven log persistence, and `qdev->bootlog` state.
- Integration role: turns async firmware logs into persistent in-kernel pages readable from debugfs and provides lightweight queue observability per DBC.
- Risks: bootlog storage is append-only until reset, dropped messages are silently possible if page allocation or MHI requeue fails, and `memcpy(log, msg, len)` intentionally copies from the struct start, so correctness depends on `str` being the first field.

## `sources/bpf-next/drivers/accel/qaic/qaic_debugfs.h`
- Purpose: small feature gate for debugfs support.
- Important symbols/configuration: `CONFIG_DEBUG_FS` guards and stubbed no-op inline fallbacks for `qaic_bootlog_register()`, `qaic_bootlog_unregister()`, and `qaic_debugfs_init()`.
- Dependencies: only the QAIC DRM device type and kernel config.
- Integration role: lets `qaic_drv.c` call debugfs hooks unconditionally.
- Study notes: straightforward header; behavior difference is entirely compile-time.

## `sources/bpf-next/drivers/accel/qaic/qaic_drv.c`
- Purpose: top-level QAIC PCI/DRM driver: device creation, user open/close, IOCTL table, MHI control-channel registration, MSI/IRQ setup, reset/shutdown/suspend handling, and auxiliary driver registration.
- Important symbols/configuration: device IDs/configs (`aic080_config`, `aic100_config`, `aic200_config`), control protocol version gate (`CNTL_MAJOR=5`, `CNTL_MINOR=0`), module param `datapath_polling`, global user IDA `qaic_usrs`, DRM ioctl table, and PCI error/PM callbacks.
- Dependencies: PCI, DRM accel, MHI controller glue, QAIC control/data/debugfs/RAS/SSR/timesync/Sahara modules, and kernel managed-resource helpers.
- Integration role: constructs `qaic_device`/`qaic_drm_device`, wires together control path and datapath resources, publishes the DRM node only once control firmware is usable, and coordinates teardown/reset across all submodules.
- Risks: user teardown versus reset uses SRCU and krefs extensively, device-online transitions are central to correctness, single-MSI fallback changes interrupt assumptions, and failure paths during probe/remove must leave MHI/DRM state consistent.

## `sources/bpf-next/drivers/accel/qaic/qaic_ras.c`
- Purpose: consumes QAIC RAS/status MHI messages, decodes device error syndromes, exposes aggregate error counters in sysfs, and escalates fatal faults.
- Important symbols/configuration: RAS header constants (`MAGIC`, `VERSION`, `HDR_SZ`), `enum err_type`/`enum err_source`, packed syndrome structs per source, counter sysfs attrs (`ce_count`, `ue_count`, `ue_nonfatal_count`), and MHI driver `qaic_ras_mhi_driver`.
- Dependencies: MHI `QAIC_STATUS` channel, PCI logging, sysfs group management, and `mhi_soc_reset()` for fatal UE handling.
- Integration role: asynchronous health/error reporting path separate from the control plane; increments persistent counters on `qdev` and can trigger device reset on uncorrectable errors.
- Risks: device-provided message lengths and source/type values are validated but still require exact wire compatibility; log output is verbose and source-specific; only one receive buffer is kept alive and must be requeued successfully.

## `sources/bpf-next/drivers/accel/qaic/qaic_ras.h`
- Purpose: public declarations for RAS registration helpers.
- Important symbols/configuration: `qaic_ras_register()` and `qaic_ras_unregister()`.
- Integration role: used by `qaic_drv.c` during module init/exit.
- Study notes: minimal interface, no feature gating.

## `sources/bpf-next/drivers/accel/qaic/qaic_ssr.c`
- Purpose: handles subsystem-reset coordination over MHI `QAIC_SSR`, including SSR state events per DBC and multi-step crashdump download/coredump production.
- Important symbols/configuration: SSR command/event bits (`DEBUG_TRANSFER_INFO`, `MEMORY_READ`, `SSR_EVENT`, `BEFORE_*`, `AFTER_*`), crashdump structs (`ssr_dump_info`, `ssr_crashdump`, `debug_info_table`), dump file metadata (`QAIC_SSR_DUMP_V1_MAGIC`), and work handlers `ssr_worker` / `ssr_dump_worker`.
- Dependencies: MHI SSR channel, DBC state machine (`set_dbc_state`, `qaic_dbc_enter_ssr`, `qaic_dbc_exit_ssr`), devcoredump, managed allocation from DRM, and device reset via `mhi_soc_reset()`.
- Integration role: bridges firmware SSR protocol into host-visible DBC state transitions and optional crashdump capture before allowing a DBC back to `IDLE`.
- Risks: crashdump collection is stateful and interruptible; mismatched DBC/event ordering forces NACK/reset paths; ownership of the reusable MEMORY_READ request buffer is subtle (`read_buf_req_queued`); failures during dump download fall back to full device reset.

## `sources/bpf-next/drivers/accel/qaic/qaic_ssr.h`
- Purpose: SSR public interface.
- Important symbols/configuration: register/unregister/init/cleanup declarations for SSR support.
- Integration role: lets the core driver initialize the SSR dump buffer and register the MHI SSR sidecar driver.
- Study notes: tiny header, but the API makes SSR a first-class lifecycle component.

## `sources/bpf-next/drivers/accel/qaic/qaic_sysfs.c`
- Purpose: exports per-DBC state through sysfs and emits uevents when DBC state changes.
- Important symbols/configuration: `struct dbc_attribute`, `dbc_state_show()`, `set_dbc_state()`, and generated attribute names `dbc%d_state`.
- Dependencies: DRM accel device kobject, `qdev->dbc[].state`, and callers across control/data/SSR paths.
- Integration role: lightweight user-visible state channel for DBC assignment/reset/SSR transitions; `set_dbc_state()` also sends `KOBJ_CHANGE` with `DBC_ID` and `DBC_STATE` env vars.
- Risks: state changes are not explicitly locked here, so callers rely on higher-level serialization; sysfs creation/removal loops must stay consistent with `num_dbc`.

## `sources/bpf-next/drivers/accel/qaic/qaic_timesync.c`
- Purpose: implements two QAIC time-sync MHI protocols: periodic host-to-device offset updates and boot-time request/ack exchange.
- Important symbols/configuration: `timesync_delay_ms`, `QTIMER_REG_OFFSET`, `QAIC_TIMESYNC_SIGNATURE`, qtimer-to-microsecond conversion macro, periodic channel state `struct mqts_dev`, and boot-time response worker types.
- Dependencies: MHI `QAIC_TIMESYNC_PERIODIC` and `QAIC_TIMESYNC` channels, device BAR access for qtimer reads, timer API, workqueues, and `qdev->qts_wq`.
- Integration role: keeps device time aligned to host UTC by sending either absolute current time or UTC-minus-device-qtimer offset, depending on protocol.
- Risks: periodic path uses a single in-flight buffer protected only by `atomic_t`; `mhi_queue_buf(..., -EAGAIN)` is treated specially; `qaic_boot_timesync_worker()` requeues receive buffers before processing to avoid gaps.

## `sources/bpf-next/drivers/accel/qaic/qaic_timesync.h`
- Purpose: time-sync public declarations.
- Important symbols/configuration: `qaic_timesync_init()`, `qaic_timesync_deinit()`, `qaic_mqts_ch_stop_timer()`.
- Integration role: init/exit and suspend logic in `qaic_drv.c`.
- Study notes: simple header; timer stop helper matters for PM suspend ordering.

## `sources/bpf-next/drivers/accel/qaic/sahara.c`
- Purpose: implements the Qualcomm Sahara boot/download protocol over MHI `QAIC_SAHARA`, supporting firmware image serving and memory-dump retrieval.
- Important symbols/configuration: Sahara command IDs, packet/transfer limits (`SAHARA_PACKET_MAX_SIZE`, `SAHARA_TRANSFER_MAX_SIZE`, `SAHARA_READ_MAX_SIZE`), family-specific firmware image tables (`aic100_image_table`, `aic200_image_table`), `struct sahara_context`, and devcoredump metadata `SAHARA_DUMP_V1_MAGIC`.
- Dependencies: firmware loader, MHI transport, devcoredump, workqueues, and MHI controller name to distinguish AIC100 non-streaming vs AIC200 streaming behavior.
- Integration role: bootstraps device firmware by answering `HELLO`/`READ_DATA`/`END_OF_IMAGE`, and later can switch into memory-debug mode to export device dumps to userspace.
- Risks: protocol parsing is strict and resets on many malformed cases; dump-table sizing is assumed to fit one MTU; streaming vs non-streaming behavior materially changes TX buffer usage; `rocket_ioctl_submit()`-style ignored return pattern is absent here, so failures are mostly visible.

## `sources/bpf-next/drivers/accel/qaic/sahara.h`
- Purpose: Sahara registration interface.
- Important symbols/configuration: `sahara_register()` and `sahara_unregister()`.
- Integration role: loaded/unloaded by `qaic_drv.c`.
- Study notes: minimal public surface.

## `sources/bpf-next/drivers/accel/rocket/Kconfig`
- Purpose: build-time config for the Rocket Rockchip NPU DRM accel driver.
- Important symbols/configuration: `CONFIG_DRM_ACCEL_ROCKET` tristate, arch/runtime deps (`ARCH_ROCKCHIP && ARM64`, `ROCKCHIP_IOMMU`, `MMU`), and selected subsystems (`DRM_SCHED`, `DRM_GEM_SHMEM_HELPER`).
- Integration role: enables the `rocket` module and documents the intended UAPI (`include/uapi/drm/rocket_accel.h`) and Mesa userspace.
- Risks/study notes: compile-test support broadens build coverage beyond target hardware.

## `sources/bpf-next/drivers/accel/rocket/Makefile`
- Purpose: build manifest for the Rocket module.
- Important symbols/configuration: composite target `rocket-y` with `rocket_core.o`, `rocket_device.o`, `rocket_drv.o`, `rocket_gem.o`, `rocket_job.o`.
- Integration role: confirms module boundaries and that scheduling, GEM, device, and per-core logic are split cleanly.
- Study notes: no conditional subcomponents here.

## `sources/bpf-next/drivers/accel/rocket/rocket_core.c`
- Purpose: per-core hardware bring-up/teardown for Rockchip NPU cores.
- Important symbols/configuration: reset IDs `srst_a`/`srst_h`, named MMIO resources `pc`, `cna`, `core`, DMA mask `40` bits, PM autosuspend setup, and `rocket_core_reset()`.
- Dependencies: platform resources, reset/clock bulk APIs, IOMMU group lookup, runtime PM, and `rocket_job_init()/fini()`.
- Integration role: turns a platform child device into a schedulable NPU core with mapped registers, PM policy, DMA settings, and job engine initialization.
- Risks: assumes resource names match DT, uses `iommu_group_get(dev)` without extra validation, and reset is a simple assert/deassert pulse with no post-check.

## `sources/bpf-next/drivers/accel/rocket/rocket_core.h`
- Purpose: core-private definitions for Rocket MMIO access and per-core state.
- Important symbols/configuration: register accessor macros for `pc`, `cna`, and `core` blocks; `struct rocket_core` fields for IRQ, clocks/resets, IOMMU group, in-flight job, reset workqueue, DRM scheduler, and fence sequencing.
- Dependencies: `rocket_registers.h`, GPU scheduler, PM/IRQ/job subsystems.
- Integration role: central structure shared by core setup and job execution paths.
- Study notes: register macros subtract block base enums, so correctness depends on `rocket_registers.h` layout.

## `sources/bpf-next/drivers/accel/rocket/rocket_device.c`
- Purpose: initializes and tears down the facade DRM device that represents all Rocket cores together.
- Important symbols/configuration: `rocket_device_init()` counts available `rockchip,rk3588-rknn-core` nodes, allocates `rdev->cores`, sets DMA limits, initializes `sched_lock`, and registers the DRM device.
- Dependencies: platform/OF discovery, DRM core, DMA API, and device-managed allocation.
- Integration role: shared container for multi-core scheduling exposed to userspace as one DRM device.
- Risks: global core count is derived from the DT globally rather than from children of a specific parent; `rocket_device_fini()` expects `num_cores == 0`.

## `sources/bpf-next/drivers/accel/rocket/rocket_device.h`
- Purpose: public Rocket device container definition.
- Important symbols/configuration: `struct rocket_device` with embedded `drm_device`, scheduler mutex, dynamic `cores[]`, and `to_rocket_device()` helper.
- Integration role: common type passed across probe, file-private, GEM, and scheduler code.
- Study notes: very small header; the global facade design is visible here.

## `sources/bpf-next/drivers/accel/rocket/rocket_drv.c`
- Purpose: top-level Rocket DRM/platform driver, including file open/close, IOMMU-domain lifetime per client, facade-device registration, per-core probe/remove, and runtime PM ops.
- Important symbols/configuration: global singleton-like `drm_dev` and `rdev`, `rocket_iommu_domain` refcounting, DRM ioctl table (`CREATE_BO`, `SUBMIT`, `PREP_BO`, `FINI_BO`), and runtime suspend/resume hooks.
- Dependencies: platform driver/DT matching, Rocket device/core/GEM/job modules, DRM accel, IOMMU, PM runtime.
- Integration role: exposes one DRM node for all cores while each open file gets its own IOMMU domain and scheduler entity.
- Risks: singleton globals mean only one Rocket facade instance is assumed; `rocket_probe()` uses `rocket_device_init(drm_dev, ...)` with a `platform_device *` argument matching the helper signature but conceptually representing the facade device, not the probed core; job submission loop later ignores per-job return values.

## `sources/bpf-next/drivers/accel/rocket/rocket_drv.h`
- Purpose: shared Rocket driver-private types.
- Important symbols/configuration: `struct rocket_iommu_domain`, `struct rocket_file_priv` with per-file IOMMU domain, `drm_mm`, and scheduler entity; exported `rocket_pm_ops`.
- Integration role: connects GEM allocation and job submission to per-file virtual address management.
- Study notes: file-private mm allocator is a key design choice for userspace-visible device virtual addresses.

## `sources/bpf-next/drivers/accel/rocket/rocket_gem.c`
- Purpose: Rocket GEM/shmem buffer management plus BO creation/prep/fini ioctls.
- Important symbols/configuration: custom GEM free path `rocket_gem_bo_free()`, `rocket_gem_create_object()`, IOMMU mapping via `drm_mm` + `iommu_map_sgtable()`, and CPU/device sync ioctls `rocket_ioctl_prep_bo()` / `rocket_ioctl_fini_bo()`.
- Dependencies: DRM shmem helpers, per-file IOMMU domain from `rocket_drv.c`, DMA sync APIs, and reservation objects for prep waits.
- Integration role: allocates shared-memory GEM BOs, assigns them device IOVA space within the file’s domain, and exposes mmap offset + DMA address to userspace.
- Risks: `drm_mm_insert_node_generic()` return is overwritten by `iommu_map_sgtable()` without an early check; if insertion failed, later cleanup may act on an uninitialized node. Free path assumes `bo->domain` and `bo->mm` were fully initialized.

## `sources/bpf-next/drivers/accel/rocket/rocket_gem.h`
- Purpose: Rocket GEM object definition and ioctl declarations.
- Important symbols/configuration: `struct rocket_gem_object` extends `drm_gem_shmem_object` with file-private pointer, IOMMU domain, `drm_mm_node`, mapped size, and offset; helper `to_rocket_bo()`.
- Integration role: shared object shape for BO lifetime, mapping, and job references.
- Study notes: `offset` exists in the object but is not populated in the visible code beyond zeroing.

## `sources/bpf-next/drivers/accel/rocket/rocket_job.c`
- Purpose: Rocket job submission/execution engine on top of DRM GPU scheduler, including user task copy-in, BO dependency handling, hardware programming, IRQ completion, timeout reset, and per-file scheduler entities.
- Important symbols/configuration: `JOB_TIMEOUT_MS`, fence helpers, `rocket_copy_tasks()`, `rocket_job_hw_submit()`, scheduler backend ops, IRQ handlers, and `rocket_ioctl_submit()`.
- Dependencies: DRM scheduler/fences/reservations, GEM lookup helpers, IOMMU attach/detach, runtime PM, core MMIO accessors, and platform IRQs.
- Integration role: converts user job arrays into scheduled work on any core, serializes per-core execution, and signals completion through explicit and implicit fences.
- Risks: `rocket_job_irq_handler_thread()` calls `iommu_detach_group(NULL, iommu_group_get(core->dev))` instead of using the attached job domain/core group directly, which looks inconsistent with `rocket_job_run()`. `rocket_ioctl_submit()` ignores `rocket_ioctl_submit_job()` return values inside the loop, so later submission failures may be silently dropped while ioctl still returns success. Timeout/reset flow stops and restarts the scheduler but assumes PM and IOMMU state stay balanced across all failure paths.

## `sources/bpf-next/drivers/accel/rocket/rocket_job.h`
- Purpose: Rocket job/task type declarations and public scheduler/job helpers.
- Important symbols/configuration: `struct rocket_task` (`regcmd`, `regcmd_count`) and `struct rocket_job` fields for BO lists, task progress, fences, IOMMU domain, and refcount.
- Integration role: shared contract between submit path, scheduler backend, and IRQ/reset handling.
- Study notes: model supports multi-task jobs executed sequentially on hardware via `next_task_idx`, with scheduler-level and hardware-level fences separated.
