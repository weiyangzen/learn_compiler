## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_mmu.c`
- Purpose: implements Panthor GPU/MCU virtual memory management, MMU AS-slot lifecycle, VM object creation/destruction, VM_BIND execution, MMU fault handling, and related suspend/reset/debugfs hooks.
- Important symbols:
  - `struct panthor_mmu` tracks MMU IRQ, AS-slot allocation/LRU/fault masks, and global VM list/workqueue.
  - `struct panthor_vm` is the core per-address-space object: `drm_gpuvm`, page tables (`io_pgtable_ops`), async bind scheduler/entity, `drm_mm` auto-VA allocator, AS binding state, heap pool pointer, and fault/unusable flags.
  - `struct panthor_vm_op_ctx` preallocates all resources needed for sync/async map/unmap so VM_BIND jobs do not allocate in DMA-signaling paths.
  - `alloc_pt()` / `free_pt()` provide custom page-table allocation via `pt_cache`; root table uses page allocator, lower levels come from reserved per-op pages.
  - `panthor_vm_active()` / `panthor_vm_idle()` attach/detach VMs to hardware AS slots with LRU eviction when slots run out.
  - `panthor_vm_map_pages()` / `panthor_vm_unmap_pages()` drive `io_pgtable_ops`; `get_pgsize()` opportunistically uses 2M pages where aligned.
  - `panthor_gpuva_sm_step_map/remap/unmap()` are the `drm_gpuvm_ops` callbacks that keep the software VA tree and hardware page tables synchronized.
  - `panthor_vm_bind_job_*()` wraps async VM_BIND in `drm_sched`.
- Dependencies/configuration:
  - Heavy use of DRM GPUVM (`drm_gpuvm`, `drm_gpuva`, `drm_exec`, `drm_sched`), ARM LPAE `io-pgtable`, dma-resv, shmem GEM backing, and Panthor helpers from device/GEM/heap/GPU/scheduler code.
  - MMU register programming depends on constants/macros from `panthor_regs.h`.
  - `CONFIG_DEBUG_FS` adds GPUVA dump support.
- Integration role:
  - This is the glue between userspace VM ioctls/internal BO mappings and the hardware MMU.
  - Scheduler/group code calls `panthor_vm_active()`, `panthor_vm_idle()`, and reservation helpers so execution groups only run when a VM is backed by a valid AS slot.
  - Fault IRQs mark VMs bad and notify the scheduler through `panthor_sched_report_mmu_fault()`.
- Risks:
  - Correctness depends on strict lock ordering around `vm->op_lock` and `mmu->as.slots_lock`.
  - Async failures intentionally poison the VM (`unusable`) instead of attempting recovery; callers must recreate VMs.
  - Partial huge-page unmaps are tricky; remap logic widens locked/unmapped regions to satisfy ARM io-pgtable restrictions.
  - AS slot reuse and reset/suspend paths can easily regress if reference counts or LRU state drift.
- Study notes:
  - Follow `panthor_vm_exec_op()` as the central execution path.
  - The driver relies on preallocation and deferred cleanup to stay safe in fence-signaling contexts.
  - VM creation splits VA space into user/kernel portions and reserves a kernel auto-VA allocator for internal BOs.

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_mmu.h`
- Purpose: public MMU/VM interface for the Panthor DRM driver.
- Important symbols/configuration:
  - Exposes lifecycle hooks: `panthor_mmu_init/unplug/pre_reset/post_reset/suspend/resume`.
  - Exposes VM operations: map/unmap, VA allocation, sync and async VM_BIND creation/execution, heap pool access, state queries (`panthor_vm_has_unhandled_faults`, `panthor_vm_is_unusable`).
  - `PANTHOR_VM_KERNEL_AUTO_VA` is the sentinel for kernel-managed auto VA allocation.
- Dependencies/integration:
  - Shared by scheduler, GEM/kernel-BO, and ioctl-facing code.
  - Uses forward declarations to avoid pulling large DRM internals into dependents.
- Risks/study notes:
  - Header declares `panthor_vm_add_bos_resvs_deps_to_job()` and `panthor_vm_add_job_fence_to_bos_resvs()` but their implementations are not visible in this subset; consumers must rely on definitions elsewhere.
  - Good entry point for understanding which MMU services other Panthor modules consume.

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_pwr.c`
- Purpose: manages the Panthor `PWR_CONTROL` block: IRQ handling, host-issued reset, L2 power transitions, and delegation/retraction of shader/tiler domain control to the MCU.
- Important symbols:
  - `struct panthor_pwr` holds IRQ plumbing plus a `pending_reqs` bitmask guarded by `reqs_lock` and a waitqueue for command completion.
  - `panthor_pwr_irq_handler()` acks PWR IRQs, logs invalid/not-allowed commands, and wakes reset waiters.
  - `panthor_pwr_reset()` issues reset commands and waits for `PWR_IRQ_RESET_COMPLETED`.
  - Domain helpers (`get_domain_*`, `panthor_pwr_domain_transition()`, `delegate_domain()`, `retract_domain()`) abstract the register layout and state-machine polling.
  - `panthor_pwr_l2_power_on()` powers L2 and delegates shader/tiler domains to MCU; `panthor_pwr_l2_power_off()` retracts dependent domains and powers everything down in safe order.
- Dependencies/configuration:
  - Requires `panthor_hw_has_pwr_ctrl(ptdev)` support and register definitions from `panthor_regs.h`.
  - Uses platform IRQ named `"gpu"` for the power block.
- Integration role:
  - Bridges GPU runtime/reset flows with firmware power delegation.
  - Keeps host-side control for L2 but hands shader/tiler management to MCU when possible.
- Risks:
  - Ordering matters: retract before host power-off, delegate only when allowed bits are set.
  - Timeout paths only log and return errors; callers need to propagate or escalate correctly.
  - L2 delegation is explicitly prohibited.
- Study notes:
  - `PWR_STATUS_DOMAIN_ALLOWED/DELEGATED` bit semantics drive nearly all decisions here.
  - The code is conservative about hanging MCU cases by retracting domains back to host control before forcing power-off.

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_pwr.h`
- Purpose: minimal external API for Panthor power-control support.
- Important symbols:
  - Initialization/unplug: `panthor_pwr_init()`, `panthor_pwr_unplug()`.
  - Reset/L2 control: `panthor_pwr_reset_soft()`, `panthor_pwr_l2_power_off()`, `panthor_pwr_l2_power_on()`.
  - PM hooks: `panthor_pwr_suspend()`, `panthor_pwr_resume()`.
- Integration role:
  - Consumed by higher-level device suspend/resume/reset logic.
- Study notes:
  - Very small surface area; most policy lives in `panthor_pwr.c`.

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_regs.h`
- Purpose: central register map and bitfield definitions for Panthor GPU, MMU, CSF, MCU, and PWR control blocks.
- Important symbols/configuration:
  - GPU identity/features: `GPU_ID`, `GPU_MMU_FEATURES`, `GPU_FEATURES`, coherence/power/cache control macros.
  - MMU block: `MMU_INT_*`, `AS_TRANSTAB`, `AS_MEMATTR`, `AS_COMMAND`, `AS_FAULTSTATUS`, `AS_TRANSCFG`, and address-space status bits.
  - CSF doorbells and flush IDs: `CSF_GPU_LATEST_FLUSH_ID`, `CSF_DOORBELL(i)`.
  - PWR block: `PWR_STATUS`, `PWR_COMMAND_*`, `PWR_*_PRESENT/READY/PWRTRANS`.
- Dependencies/integration:
  - Shared by MMU, scheduler, power-control, and likely firmware/device code.
  - Encodes hardware ABI; many higher-level decisions are direct translations of these bits.
- Risks:
  - Bitfield macros are hardware-contract critical; any mismatch corrupts programming.
  - Some macros embed semantic assumptions, e.g. domain IDs matching bit positions in `PWR_STATUS`.
- Study notes:
  - This file is the quickest way to decode register accesses throughout Panthor.
  - Distinguish older generic GPU power registers from the newer `PWR_CONTROL` block used in `panthor_pwr.c`.

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_sched.c`
- Purpose: implements Panthor’s firmware-assisted CSF scheduler, including group/queue objects, job submission, tick-based group rotation, syncwait handling, timeout/reset integration, tiler OOM handling, and per-file resource accounting.
- Important symbols:
  - `struct panthor_scheduler` owns scheduler workqueues, runnable/idle/waiting group lists, CSG slot state, PM tracking, and reset coordination.
  - `struct panthor_group` models a firmware scheduling group: bound VM, queue array, queue masks, fatal/timedout state, suspend buffers, sync objects, and work items.
  - `struct panthor_queue` wraps a DRM scheduler/entity per firmware queue, ring buffer BO, FW interface buffers, syncwait state, timeout state, per-queue fence timeline, and profiling slots.
  - `struct panthor_job` is a submitted indirect CS job with done fence, queue index, ring-buffer placement, and profiling metadata.
  - `tick_work()` is the core host scheduler: syncs current FW state, selects groups by priority/round-robin while respecting AS-slot pressure, suspends/evicts/restarts CSGs, updates runtime PM/devfreq, and reschedules itself.
  - `queue_run_job()` emits a fixed instruction prologue/epilogue around userspace CS, updates queue ring buffer state, schedules/rings doorbells, and attaches completion fences.
  - `sched_process_csg_irq_locked()` / `process_fw_events_work()` convert firmware IRQs into state updates, job completion checks, fault processing, and tick/sync work.
- Dependencies/configuration:
  - Built on DRM GPU scheduler, Panthor firmware interface helpers, MMU VM activation, kernel BO helpers, heap management, runtime PM, and devfreq hooks.
  - Uses fixed `JOB_TIMEOUT_MS`, `MAX_CSG_PRIO`, and firmware-reported limits (`group_num`, `stream_num`, scoreboard slots).
- Integration role:
  - This is the execution heart of the Panthor driver: it turns submitted queue jobs into firmware-visible ring-buffer work and arbitrates limited hardware CSG slots among groups.
  - Depends on MMU code for VM liveness and AS assignment; MMU faults feed back via `panthor_sched_report_mmu_fault()`.
  - Group/queue creation ties together VM ownership, firmware interface memory, private kernel BOs, and DRM scheduling entities.
- Risks:
  - Very concurrency-heavy: scheduler lock, reset lock, queue fence spinlocks, workqueues, IRQ/work split, and runtime PM state all interact.
  - Tick scheduling logic is subtle, especially partial ticks, RT preemption, AS-slot scarcity, and reset races.
  - Job completion depends on firmware-updated sync objects and timeout suspension/resumption behavior; mistakes can produce false timeouts or leaked in-flight jobs.
  - Tiler OOM recovery intentionally allocates memory off the DMA-signaling path via a dedicated workqueue.
- Study notes:
  - Read in this order: group/queue structs, `group_create_queue()`, `panthor_group_create()`, `queue_run_job()`, IRQ processing, then `tick_work()`.
  - The host does not directly execute user command streams; it wraps them in a generated instruction sequence for cache flush, profiling, sync signaling, and error-barrier behavior.
  - `GROUP_REGISTERED` xarray mark distinguishes fully initialized groups from partially constructed entries.

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_sched.h`
- Purpose: exported scheduler/group/job API for the rest of the Panthor driver.
- Important symbols:
  - Group lifecycle and state queries: `panthor_group_create/destroy/get_state`, pool create/destroy.
  - Job lifecycle: `panthor_job_create/get/put`, `panthor_job_vm()`, `panthor_job_update_resvs()`.
  - Scheduler lifecycle and reset/PM hooks: `panthor_sched_init/unplug/pre_reset/post_reset/suspend/resume`.
  - Event bridges: `panthor_sched_report_mmu_fault()`, `panthor_sched_report_fw_events()`, `panthor_sched_prepare_for_vm_destruction()`.
  - Accounting helpers: `panthor_fdinfo_gather_group_mem_info()`, `panthor_fdinfo_gather_group_samples()`.
- Integration role:
  - Shared surface between ioctl/device code and the large scheduler implementation.
- Study notes:
  - The API makes the split clear: group management is userspace-facing, while scheduler suspend/reset/event entry points are device-internal.

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_trace.h`
- Purpose: defines Panthor tracepoints for GPU power-state visibility and job IRQ latency/contents.
- Important symbols:
  - `TRACE_EVENT_FN(gpu_power_status, ...)` records shader/tiler/L2 power bitmaps and hooks custom register/unregister callbacks from `panthor_hw.h`.
  - `TRACE_EVENT(gpu_job_irq, ...)` records firmware job IRQ event mask and handler duration in ns.
- Dependencies/configuration:
  - Standard Linux tracepoint infrastructure; includes `panthor_hw.h` for callback symbols.
- Integration role:
  - Observability only; useful for debugging power sequencing and delayed firmware IRQ processing.
- Risks/study notes:
  - `gpu_job_irq` measures only interrupt-handler enqueue latency, not full downstream workqueue processing, which the comment explicitly notes.

## `sources/bpf-next/drivers/gpu/drm/pl111/Kconfig`
- Purpose: build configuration for the ARM PL111 CLCD DRM driver.
- Important symbols/configuration:
  - `config DRM_PL111` is tristate, depends on `DRM`, ARM/ARM64/`COMPILE_TEST`, `VEXPRESS_CONFIG` constraints, and `COMMON_CLK`.
  - Selects `DRM_CLIENT_SELECTION`, `DRM_KMS_HELPER`, `DRM_GEM_DMA_HELPER`, `DRM_BRIDGE`, `DRM_PANEL_BRIDGE`.
  - Module name when built as module: `pl111_drm`.
- Integration role:
  - Enables the whole PL111 driver subtree and pulls in required DRM helper subsystems.
- Study notes:
  - Dependency set reflects a DMA-backed simple KMS driver with optional bridge/panel plumbing.

## `sources/bpf-next/drivers/gpu/drm/pl111/Makefile`
- Purpose: object composition for the PL111 DRM driver.
- Important symbols/configuration:
  - Core objects: `pl111_display.o`, `pl111_versatile.o`, `pl111_drv.o`.
  - Conditional objects: `pl111_nomadik.o` for `CONFIG_ARCH_NOMADIK`, `pl111_debugfs.o` for `CONFIG_DEBUG_FS`.
  - Final module target: `pl111_drm.o`.
- Integration role:
  - Shows platform split between common display code and variant-specific pieces.
- Study notes:
  - `pl111_drv.o`, `pl111_versatile.o`, `pl111_nomadik.o` are not in this prompt, so only composition can be noted here.

## `sources/bpf-next/drivers/gpu/drm/pl111/pl111_debugfs.c`
- Purpose: exposes a debugfs register dump for PL111.
- Important symbols:
  - `pl111_reg_defs[]` lists a fixed set of timing/base/control/IRQ/current-address registers.
  - `pl111_debugfs_regs()` reads each register via `readl()` from `priv->regs`.
  - `pl111_debugfs_init()` registers a single `"regs"` debugfs entry.
- Dependencies/integration:
  - Uses `drm_debugfs` and `pl111_drm_dev_private`.
- Risks/study notes:
  - Pure read-only diagnostics; register coverage is selective, not exhaustive.

## `sources/bpf-next/drivers/gpu/drm/pl111/pl111_display.c`
- Purpose: implements the PL111 display pipe, IRQ/vblank handling, mode validation, atomic plane checks, enable/disable/update sequencing, and a custom clock-divider clock.
- Important symbols:
  - `pl111_irq()` handles `CLCD_IRQ_NEXTBASE_UPDATE`, forwards vblank, and clears interrupt status.
  - `pl111_mode_valid()` enforces optional memory-bandwidth limits derived from mode timing and framebuffer depth.
  - `pl111_display_check()` validates 16-pixel horizontal granularity, DMA base alignment, pitch matching visible width, and forces full mode change if framebuffer format changes.
  - `pl111_display_enable()` programs timing registers, sync/polarity bits, grayscale behavior, bridge timing compensation, pixel-format-specific control bits, powers panel in two stages, and enables vblank support when available.
  - `pl111_display_update()` writes next framebuffer base and arms/sends pending vblank events.
  - `pl111_clk_div_*()` exposes the CLCD divider as a common-clock provider backed by `CLCD_TIM2`.
  - `pl111_display_init()` wires the simple display pipe and optional vblank hooks.
- Dependencies/configuration:
  - Uses DRM simple KMS helpers, DMA framebuffer helpers, common clock framework, connector/bridge bus flags, and variant metadata from `pl111_drm.h`.
  - Behavior changes with variant flags such as `broken_clockdivider`, `broken_vblank`, `st_bitmux_control`, `external_bgr`.
- Integration role:
  - This is the main display-engine implementation used by the PL111 driver core.
  - Abstracts enough variant behavior to let one pipe implementation serve PL110/PL111/ST derivatives.
- Risks:
  - Pixel-format mapping is variant-sensitive; wrong `CNTL_*` combinations can swap channels or select unsupported bus packing.
  - `TIM2` is shared between enable path and clock framework, hence the dedicated `tim2_lock`.
  - Format changes are only considered safe through full mode re-enable.
- Study notes:
  - The bridge `setup_time_ps` inversion of `TIM2_IPC` is a notable hardware workaround.
  - Clock-divider math uses encoded divider fields where bypass is represented by `TIM2_BCD`.

## `sources/bpf-next/drivers/gpu/drm/pl111/pl111_drm.h`
- Purpose: internal PL111 header defining register offsets/bitfields, variant descriptors, and device-private state shared across PL111 driver files.
- Important symbols:
  - Register and bit macros for CLCD timing/control/IRQ/palette registers and `TIM2`/`CNTL` fields.
  - `struct pl111_variant_data` captures hardware differences: PL110 vs PL111 vs ST LCDC, BGR routing, broken clock/vblank behavior, supported formats, default fb depth.
  - `struct pl111_drm_dev_private` contains DRM object pointers, MMIO base, clock/divider state, connector/bridge/panel links, variant callbacks, and memory-bandwidth limit.
  - Prototypes: `pl111_display_init()`, `pl111_irq()`, `pl111_debugfs_init()`.
- Dependencies/integration:
  - Shared by display, debugfs, and likely variant/core driver files.
- Risks/study notes:
  - This header encodes much of the PL111 hardware ABI; variant flags are central to understanding conditionals in `pl111_display.c`.
  - `priv->ctrl`/`priv->ienb` indirection suggests some variants use different control/IRQ register locations.
