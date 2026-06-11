## `sources/bpf-next/drivers/accel/ivpu/ivpu_job.c`
- Purpose: core IVPU job submission path, command-queue lifecycle, doorbell registration, job completion, abort/recovery interaction, and DRM ioctl entrypoints for legacy submit and managed command queues.
- Important symbols: `ivpu_cmdq_*` manages queue alloc/register/reset/destroy; `ivpu_job_submit()` inserts jobs into `submitted_jobs_xa`; `ivpu_job_prepare_bos_for_submit()` binds BOs, validates command/preemption buffers, and installs reservation fences; `ivpu_job_done_callback()` consumes FW job-done IPC; `ivpu_context_abort_work_fn()` coordinates MMU-fault/engine-reset fallout.
- Dependencies: tightly coupled to BO management (`ivpu_bo_*`), MMU fault state (`ivpu_mmu_*`), FW/IPC/JSM control (`ivpu_jsm_*`, `ivpu_ipc_consumer_*`), runtime PM (`ivpu_rpm_get/put`), tracepoints, and shared ABI structs from `vpu_jsm_api.h` / `vpu_boot_api.h`.
- Integration role: bridges userspace DRM submit ioctls to FW-visible `vpu_job_queue` entries and uses `dma_fence` plus GEM reservations to synchronize shared buffers with the rest of DRM.
- Risks: locking is nontrivial (`submitted_jobs_lock` plus `file_priv->lock`), with reset/abort paths intentionally interleaving; queue-full and XA allocation failures are surfaced late in submit; `ivpu_cmdq_unregister()` ignores intermediate JSM errors and still erases local state; job completion mutates BO status through `job->bos[0]`, so command buffer position is ABI-significant.
- Study notes: legacy submit maps priority through `ivpu_job_to_jsm_priority()` and always uses `cmdq_id == 0`; managed command queues allow userspace-supplied preemption buffers; HW scheduling mode adds `CREATE_CMD_QUEUE`, scheduling properties, engine-reset handling, and post-reset engine resume.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_job.h`
- Purpose: declares the in-kernel job and command-queue objects plus public job/abort/consumer entrypoints used by the rest of the IVPU driver.
- Important symbols: `struct ivpu_cmdq` holds queue BO, doorbell id, preemption buffers, priority, and legacy flag; `struct ivpu_job` is a flex-array object holding BO refs, completion fence, VPU command address, FW status, and optional preemption buffers.
- Dependencies: includes `ivpu_gem.h` for `struct ivpu_bo`; relies on `vpu_job_queue` layout from firmware API headers included transitively elsewhere.
- Integration role: central shared contract between submit, PM/recovery, and tracing code.
- Risks: `bos[]` uses `__counted_by(bo_count)`, so callers must size/fill correctly; `cmdq_id`/`job_id` are separate identifiers with different lifetimes.
- Study notes: function surface shows the main external hooks: ioctls, context abort/reset, job-done IPC setup, and global job abort.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_jsm_msg.c`
- Purpose: thin wrappers around host<->firmware JSM IPC messages for doorbells, engine control, tracing, scheduling, metric streaming, DCT, and state dump.
- Important symbols: `ivpu_jsm_msg_type_to_str()` is the trace/debug decoder; each `ivpu_jsm_*` function populates `struct vpu_jsm_msg`, calls `ivpu_ipc_send_receive*()`, and extracts typed payload results where needed.
- Dependencies: `ivpu_ipc_send_receive`, `ivpu_ipc_send_receive_internal`, `ivpu_ipc_send_and_wait`, PM recovery hooks, hardware idle wait, and ABI payload layouts from `vpu_jsm_api.h`.
- Integration role: isolates wire-format details from higher-level modules like jobs, PM, tracing, and metric streaming.
- Risks: most wrappers only validate `engine == VPU_ENGINE_COMPUTE`; several functions ignore their `size`-style inputs except for bounded copy (`ivpu_jsm_dyndbg_control()` uses `strscpy`); timeout selection is per-command and behavior differs between normal and `_internal` IPC helpers.
- Study notes: HWS and OS scheduling share unregister/register plumbing but use different payloads; engine reset/resume failures escalate to full driver recovery.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_jsm_msg.h`
- Purpose: public declarations for JSM IPC helper functions.
- Important symbols: exposes separate helpers for OS doorbells, HWS command queues, tracing, metric streamer, power/DCT, and dump operations.
- Dependencies: directly includes `vpu_jsm_api.h`, so users of this header see JSM ABI types such as `struct vpu_jsm_msg`.
- Integration role: narrow interface layer between policy code and firmware transport.
- Risks: header forward-declares `struct ivpu_device` only indirectly; consumers must include a definition elsewhere.
- Study notes: API surface mirrors the implementation closely, making this header a quick map of supported firmware commands.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_mmu.c`
- Purpose: programs the IVPU SMMU/MMU registers, owns command/event queue memory, installs stream/context tables, invalidates TLBs, and handles MMU fault/error interrupts.
- Important symbols: large register/mask set defines the hardware contract; `ivpu_mmu_reset()` brings queues/registers online; `ivpu_mmu_cmdq_sync()` submits MMU commands and waits for consumer progress; `ivpu_mmu_cdtab_entry_set()` updates context descriptors; `ivpu_mmu_irq_evtq_handler()` translates MMU events into per-context fault state and abort work.
- Dependencies: direct register IO macros (`REGV_*`, `REG_SET_FLD`, `REG_GET_FLD`), context table structs from `ivpu_mmu.h`, per-context state via `context_xa`, and PM recovery on unrecoverable global/reserved-context faults.
- Integration role: hardware translation backbone for BO mapping and fault containment; job recovery paths depend on its ability to disable further SSID events and discard queued faults.
- Risks: correctness depends on explicit cache flushes when snooping is disabled; event/command queue producer-consumer wrap logic is hardware-specific; `ivpu_mmu_cdtab_entry_set()` rejects only `ssid > COUNT`, so boundary use deserves scrutiny; some helper calls in fault-disabling path ignore return values.
- Study notes: stream table only links stream IDs 0 and 3; global/reserved contexts are intentionally configured to turn faults into visible device events; MMU “on” state gates invalidations and descriptor reconfiguration.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_mmu.h`
- Purpose: shared MMU state definitions and exported MMU control/IRQ helpers.
- Important symbols: `struct ivpu_mmu_info` owns a mutex, CD/stream tables, cmd/event queues, and an `on` bit; exported APIs cover init/enable/disable, context descriptor updates, TLB invalidation, IRQ handling, and fault-event suppression.
- Dependencies: requires `struct ivpu_mmu_pgtable` from `ivpu_mmu_context.h` at call sites even though the header only forward-uses it in prototypes.
- Integration role: common state container embedded in `struct ivpu_device`.
- Risks: queue state is shared mutable hardware-facing memory, so callers must respect locking assumptions.
- Study notes: comments document the lock coverage precisely, useful when following multi-module fault/recovery flows.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_mmu_context.c`
- Purpose: software page-table manager for IVPU virtual address spaces, including multi-level page-table allocation, SGT mapping/unmapping, read-only transitions, and address-space allocation via `drm_mm`.
- Important symbols: `ivpu_pgtable_alloc_page()` creates WC-mapped page-table pages and DMA maps them; `ivpu_mmu_context_map_sgt()` walks DMA SG entries into 4-level tables; contiguous 64K mapping uses `IVPU_MMU_ENTRY_FLAG_CONT`; `ivpu_mmu_context_set_pages_ro()` splits contiguous mappings as needed before setting RO bits.
- Dependencies: depends on global MMU control (`ivpu_mmu_cd_set/clear`, `ivpu_mmu_invalidate_tlb`), hardware ranges from `vdev->hw`, and DRM MM.
- Integration role: per-context virtual memory backend for BO placement and access control; reserved/global contexts are special-cased during init/fini.
- Risks: page-table tree uses several nested pointer arrays with manual cleanup, making partial-allocation failure paths important; SG size accounting must exactly match BO size; RO conversion can fragment former 64K contiguous mappings; unmap does not reclaim empty intermediate tables.
- Study notes: context id 0 gets runtime/shave range, nonzero contexts get broader user/dma range; reserved context pre-installs an empty root page table and context descriptor so faults route predictably.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_mmu_context.h`
- Purpose: declares per-context MMU/page-table data structures and mapping/address-allocation APIs.
- Important symbols: `IVPU_MMU_PGTABLE_ENTRIES` is 512; `struct ivpu_mmu_pgtable` stores sparse pointer trees plus root DMA address; `struct ivpu_mmu_context` combines a mutex, DRM allocator, pgtable, CD-valid flag, and SSID.
- Dependencies: includes `drm_mm.h`; callers need SG-table and range definitions from other headers.
- Integration role: public contract between BO/memory code and low-level MMU programming.
- Risks: triple-pointer layout is memory-heavy and easy to misuse without disciplined init/fini.
- Study notes: exported APIs separate allocator operations (`insert_node/remove_node`) from DMA mapping operations.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_ms.c`
- Purpose: userspace metric-streamer control path, including stream start/stop, buffer rotation, data copying, info query, and per-file cleanup.
- Important symbols: `struct ivpu_ms_instance` tracks one metric-group mask, double-buffer state, and leftover unread bytes; `ivpu_ms_start_ioctl()` sizes a global BO using FW-reported `sample_size`; `copy_samples_to_user()` swaps active/inactive buffers on each update; `ivpu_ms_cleanup_all()` tears down all file instances during reset/recovery.
- Dependencies: runtime PM, BO allocation/mapping, JSM metric-streamer commands, per-file `ms_lock` and instance list.
- Integration role: translates the JSM metric-streaming ABI into a DRM ioctl model with persistent per-open instances and host-side buffering.
- Risks: no explicit synchronization with asynchronous FW metric notifications is visible here; user-copy path depends on `leftover_*` bookkeeping staying consistent; `ivpu_ms_get_info_ioctl()` does not runtime-resume the device before direct JSM use, unlike other ioctls.
- Study notes: buffer size is `read_period_samples * sample_size * 2 * 2`, page-aligned, and capped by global VPU range size; querying data size with `buffer_size == 0` is a supported fast path.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_ms.h`
- Purpose: declares metric-streamer instance state and ioctl/cleanup entrypoints.
- Important symbols: `struct ivpu_ms_instance` captures BO, mask, double-buffer addresses/pointers, and leftover-copy state.
- Dependencies: uses `list_head` and opaque BO/device/file structs.
- Integration role: shared state definition consumed by file-private management code.
- Risks: leftover byte tracking is raw pointer arithmetic into BO-mapped memory; callers must serialize through `ms_lock`.
- Study notes: the header exposes cleanup helpers both per-file and device-wide, matching PM reset behavior.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_pm.c`
- Purpose: IVPU power-management and recovery engine, covering suspend/resume, runtime PM, reset orchestration, job timeout detection, DCT control, and recovery-trigger work items.
- Important symbols: `ivpu_pm_prepare_cold_boot()` resets software-visible FW/job/IPC state; `ivpu_resume()` powers HW, enables MMU, boots FW, and falls back from warm to cold boot; `ivpu_pm_trigger_recovery()` schedules recovery once; `ivpu_job_timeout_work()` distinguishes OS scheduling full recovery from HWS context abort/reset-engine handling.
- Dependencies: firmware loader/boot, MMU, IPC/JSM, coredump, job and metric-stream cleanup, PCI PM, runtime PM, and tracepoints.
- Integration role: system-level coordinator ensuring resets serialize against submission via `reset_lock`, and ensuring device state is rebuilt after hangs or system/runtime power transitions.
- Risks: many paths continue after partial failures to collect dumps or enter D0i3; timeout policy is tunable via module params and interacts with FW heartbeat semantics; recovery gating relies on atomic flags and delayed work ordering.
- Study notes: runtime suspend disables MMU before entering low power; HWS timeout path does not immediately full-reset, instead dumps state and queues `context_abort_work`; autosuspend is disabled by setting delay `-1` when recovery is disabled.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_pm.h`
- Purpose: declares PM state container and exported PM/recovery/runtime helpers.
- Important symbols: `struct ivpu_pm_info` stores recovery and timeout work items, reset rwsem, reset/engine-reset counters, and DCT percentage.
- Dependencies: uses Linux workqueue and rwsem types; ties into PCI and generic device callbacks.
- Integration role: small public surface used by probe/remove, job submission, and IRQ/recovery code.
- Risks: external callers must honor `__must_check` on `ivpu_rpm_get()`.
- Study notes: header layout mirrors major PM subsystems: init/enable/disable, callbacks, reset, runtime refs, recovery, and DCT.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_sysfs.c`
- Purpose: exports read-only device metrics through sysfs: accumulated busy time, current resident memory usage, scheduling mode, and DPU max/current frequency.
- Important symbols: `npu_busy_time_us_show()` uses `submitted_jobs_xa` plus `busy_start_ts/busy_time`; `npu_memory_utilization_show()` sums resident BO sizes; `sched_mode_show()` maps FW mode to `"HW"`/`"OS"`; `ivpu_sysfs_init()` installs the attribute group.
- Dependencies: BO residency helpers, FW state, HW frequency accessors, runtime PM for conditional current-frequency reads.
- Integration role: observability surface for userspace tooling without new ioctls.
- Risks: busy-time read holds `submitted_jobs_lock`, and the doc warns about frequent polling; memory utilization includes only resident BOs, not all allocations.
- Study notes: attribute docs are inline kernel-doc style and clarify intended semantics and polling expectations.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_sysfs.h`
- Purpose: minimal declaration for sysfs initialization.
- Important symbols: `ivpu_sysfs_init(struct ivpu_device *vdev)`.
- Dependencies: includes `ivpu_drv.h` to expose `struct ivpu_device`.
- Integration role: lets probe/setup code register the attribute group.
- Risks: none visible beyond ordinary init ordering.
- Study notes: intentionally tiny header.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_trace.h`
- Purpose: defines tracepoints for PM events, job lifecycle, and JSM message traffic.
- Important symbols: `TRACE_EVENT(pm)`, `TRACE_EVENT(job)`, and `TRACE_EVENT(jsm)`; the JSM tracepoint converts enum message type through `ivpu_jsm_msg_type_to_str()`.
- Dependencies: requires `ivpu_job.h`, `ivpu_jsm_msg.h`, `ivpu_ipc.h`, and Linux tracepoint infrastructure.
- Integration role: common debugging/telemetry layer consumed throughout the IVPU driver via `trace_pm`, `trace_job`, and presumably `trace_jsm`.
- Risks: tracepoint field extraction dereferences live job/message structs, so call sites must pass valid objects.
- Study notes: `TRACE_INCLUDE_FILE ivpu_trace` plus `define_trace.h` pattern indicates standard split declaration/instantiation arrangement.

## `sources/bpf-next/drivers/accel/ivpu/ivpu_trace_points.c`
- Purpose: instantiates the tracepoints declared in `ivpu_trace.h`.
- Important symbols: `CREATE_TRACE_POINTS` under `#ifndef __CHECKER__`.
- Dependencies: includes only `ivpu_trace.h`.
- Integration role: single translation unit that emits tracepoint definitions for the driver.
- Risks: none visible; this file exists purely for build/link mechanics.
- Study notes: sparse/checker builds avoid tracepoint creation via the guard.

## `sources/bpf-next/drivers/accel/ivpu/vpu_boot_api.h`
- Purpose: firmware boot ABI header shared with the driver, defining boot API versioning, firmware image header, boot parameters, tracing buffer format, and scheduling/power-related boot constants.
- Important symbols: `VPU_BOOT_API_VER_{MAJOR,MINOR,PATCH}` = `3.29.4`; `struct vpu_firmware_header` includes runtime size and preemption buffer sizing/max fields; `struct vpu_boot_params` is the packed host-provided boot contract; `VPU_SCHEDULING_MODE_{OS,HW}` and DCT/present-period constants affect driver policy.
- Dependencies: pure ABI header, packed to 4-byte alignment.
- Integration role: binary compatibility layer between kernel driver and firmware image/boot memory.
- Risks: field order/alignment is ABI-critical; comments note some fields are compile-time tooling inputs or deprecated but still present; preemption buffer sizes are defined for a 2-job queue and must be adapted by host code.
- Study notes: tracing buffer header and boot params expose many firmware-observable knobs the rest of the IVPU code consumes indirectly.

## `sources/bpf-next/drivers/accel/ivpu/vpu_jsm_api.h`
- Purpose: major shared ABI for runtime JSM IPC, including message enums, payload layouts, job queue formats, scheduling/logging structures, metric-streaming descriptors, and status codes.
- Important symbols: version `3.33.0`; status code range `0xE..0x1F` means engine reset required; `struct vpu_job_queue_entry`, `struct vpu_job_queue_header`, and `struct vpu_job_queue` define the submission ring layout used by `ivpu_job.c`; numerous `VPU_JSM_MSG_*` enums and payload structs define the firmware wire contract.
- Dependencies: packed to 8-byte alignment; intended for shared host/firmware inclusion.
- Integration role: most IVPU runtime modules depend on this file directly or indirectly for binary layout and semantic constants.
- Risks: many fields are overloaded across scheduling modes; comments document deprecated aliases and compatibility fields that still affect layout; host must honor 64B alignment for `struct vpu_jsm_msg`.
- Study notes: this header is the best single source for understanding how job submission, HWS queues, tracing, native fences, metric streaming, and power control are encoded on the wire.

## `sources/bpf-next/drivers/accel/qaic/Kconfig`
- Purpose: build-time enablement for the Qualcomm Cloud AI accelerator DRM driver.
- Important symbols/config: `CONFIG_DRM_ACCEL_QAIC` is tristate; depends on `DRM_ACCEL`, `PCI`, `HAS_IOMEM`, and `MHI_BUS`; selects `CRC32` and `WANT_DEV_COREDUMP`.
- Dependencies: kernel Kconfig infrastructure and MHI subsystem availability.
- Integration role: gates compilation of the `qaic` module and its IOCTL-based accelerator interface.
- Risks: none in code, but coredump and CRC32 are hard-selected once enabled.
- Study notes: help text explicitly frames the driver as PCIe inference workload acceleration.

## `sources/bpf-next/drivers/accel/qaic/Makefile`
- Purpose: object composition for the QAIC driver.
- Important symbols/config: builds monolithic `qaic.o` from controller/data/control/SSR/sysfs/timesync/etc.; conditionally adds `qaic_debugfs.o` under `CONFIG_DEBUG_FS`.
- Dependencies: tied to `CONFIG_DRM_ACCEL_QAIC`.
- Integration role: identifies major source modules present in the QAIC subsystem.
- Risks: none directly; useful for spotting cross-file ownership.
- Study notes: no per-family split at build level, so runtime branching handles AIC100 vs AIC200.

## `sources/bpf-next/drivers/accel/qaic/mhi_controller.c`
- Purpose: QAIC-side MHI controller registration and power/reset sequencing, plus static channel/event configuration for AIC100/AIC200 devices.
- Important symbols: large `aic100_channels[]` / `aic200_channels[]` tables define MHI endpoint names, channel numbers, directions, execution-environment masks, and ring sizes; `mhi_cntrl_configs[]` packages those tables; `qaic_mhi_register_controller()` allocates/configures/registers the controller and powers it up; `mhi_read_reg()` contains a hardware-version register quirk workaround.
- Dependencies: MHI core APIs, PCI device, QAIC reset helper `qaic_dev_reset_clean_local_state()`, firmware image paths by family, and module param `mhi_timeout_ms`.
- Integration role: brings up the transport layer used by higher QAIC modules for control, timesync, SSR, telemetry, logging, and likely data/control messaging.
- Risks: controller behavior is heavily table-driven, so wrong channel definitions are ABI-breaking; special-case `SOC_HW_VERSION` read interception hides bad hardware reads and is essential to link-up logic; async power-up retries only handle a specific `SBL` case.
- Study notes: AIC200 trims the channel set versus AIC100; `shared_msi` changes IRQ flags; runtime PM callbacks are stubs here, so power is managed externally.

## `sources/bpf-next/drivers/accel/qaic/mhi_controller.h`
- Purpose: declares QAIC MHI controller lifecycle helpers.
- Important symbols: register/free/start-reset/reset-done APIs.
- Dependencies: opaque `struct mhi_controller`, `struct pci_dev`.
- Integration role: small boundary between QAIC core driver and MHI transport setup.
- Risks: reset APIs assume caller coordinates with broader QAIC device state.
- Study notes: no extra state types are exposed here, keeping MHI internals localized.

## `sources/bpf-next/drivers/accel/qaic/qaic.h`
- Purpose: central QAIC internal header defining device/user/BO/DBC structures, state enums, helpers, and cross-module function declarations.
- Important symbols: `struct qaic_device` owns PCI, MHI channels, DBC array, workqueues, reset/SSR bookkeeping, and DRM link; `struct dma_bridge_chan` models one DMA bridge channel with queue memory, state machine, and synchronization; `struct qaic_bo` adds SGT, slicing, DBC association, transfer completion, and perf timestamps to GEM objects; enums `dev_states` and `dbc_states` define lifecycle state machines.
- Dependencies: DRM GEM/DRM device, MHI, PCI, SRCU, workqueues, QAIC protocol structs such as `dbc_req` referenced elsewhere.
- Integration role: the backbone shared header for nearly every QAIC source file, exposing both object layout and subsystem entrypoints.
- Risks: many structs carry concurrent state protected by different primitives (`mutex`, `spinlock`, `SRCU`, completions, waitqueues), so ownership must be traced carefully; DBC state transitions and SSR sentinel handling are central to correctness.
- Study notes: macros show DBC MMIO layout (`QAIC_DBC_BASE`, `QAIC_DBC_OFF(i)`); function list outlines subsystem split: control path, data path, GEM/BO ioctls, IRQ polling, SSR hooks, and sysfs management.
