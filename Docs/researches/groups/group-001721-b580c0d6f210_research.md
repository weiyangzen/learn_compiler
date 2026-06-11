## `sources/bpf-next/drivers/gpu/drm/msm/msm_gem_shrinker.c`
- Purpose: DRM/MSM GEM memory reclaim path. It exposes a shrinker for reclaiming purgeable/evictable GEM buffers and a separate vmap purge notifier for dropping CPU mappings.
- Important symbols: `enable_eviction` module param gates swap-backed eviction; `can_swap()` and `can_block()` decide reclaim aggressiveness; `with_vm_locks()` acquires all VM reservation locks associated with an object before `msm_gem_purge()` / `msm_gem_evict()`.
- Reclaim stages in `msm_gem_shrinker_scan()` progress from cheap to expensive: purge `dontneed`, evict `willneed` when swap exists, then optionally wait for idle and retry active objects. `trace_msm_gem_shrink()` records per-stage results.
- `msm_gem_shrinker_vmap()` walks LRU lists (`dontneed`, `willneed`, `pinned`) and calls `msm_gem_vunmap()` up to `vmap_shrink_limit`.
- Dependencies/integration: tied to `msm_drm_private->lru`, DRM GEM LRU helpers, GPUVM reservation objects, and tracepoints.
- Risks/study notes: reclaim skips objects on reservation-lock contention rather than retrying; `wait_for_idle()` only waits briefly; comment says eviction is “default disabled” but `enable_eviction` is initialized `true`, so the comment appears stale.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_gem_submit.c`
- Purpose: implements the legacy GEM submit ioctl path, from userspace command/BO parsing through scheduler job creation, locking, pinning, relocation patching, fence export, and enqueue.
- Important symbols: `submit_create()` allocates `struct msm_gem_submit`, a hardware fence, and the `drm_sched_job`; `submit_lookup_objects()` and `submit_lookup_cmds()` validate user arrays; `submit_lock_objects()` / `_vmbind()` use `drm_exec`; `submit_pin_objects()` resolves/pins VMAs and moves BOs into pinned LRU state.
- Synchronization model: queue-wide `queue->lock` serializes submit setup and fence-id allocation; object/VM locking uses `drm_exec`; implicit synchronization comes from `drm_sched_job_add_implicit_dependencies()` unless disabled by flags.
- Relocation path: `submit_reloc()` maps the command buffer CPU-side, validates monotonic reloc offsets, resolves target BO IOVAs, applies shift/or transforms, and patches dwords in-place. This is rejected if `gpu->allow_relocs` is false.
- Fence handling: input fences may arrive via sync_file or syncobj dependencies; output fence can be exported as fence FD and/or stored in `queue->fence_idr`; `submit_attach_object_fences()` updates BO or VM reservation objects with the scheduled completion fence.
- Integration role: this is the main bridge between userspace UAPI (`drm_msm_gem_submit`) and ringbuffer scheduling via `drm_sched_entity_push_job()`.
- Risks/study notes: heavy error-path complexity; BOs are pinned before command validation completes; vmbind and non-vmbind contexts diverge in validation/reloc handling; user-provided fence sequence numbers rely on queue-lock serialization plus `idr` assumptions.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_gem_vma.c`
- Purpose: manages GPU virtual address mappings and the VM_BIND ioctl path, including VMA lifecycle, page-table operation logging, async VM update jobs, and VM teardown.
- Important symbols: `struct msm_vm_op` models deferred MAP/UNMAP pgtable work; `struct msm_vm_bind_job` wraps a scheduler job plus copied userspace ops and preallocated MMU pages; `msm_gem_vm_create()` builds either kernel-managed or userspace-managed (`VM_BIND`) GPUVMs.
- VMA lifecycle: `msm_gem_vma_new()` allocates/links a `drm_gpuva`; managed VMs allocate addresses through `drm_mm`; `msm_gem_vma_map()` / `_unmap()` call MMU map/unmap helpers and track `mapped`; `msm_gem_vma_close()` removes bookkeeping and range allocation.
- GPUVM state machine integration: `msm_gpuvm_ops` hooks `sm_step_map`, `sm_step_remap`, and `sm_step_unmap` translate DRM GPUVA state-machine callbacks into queued `msm_vm_op`s. The unmap path special-cases in-place remap so flag changes can avoid touching page tables.
- VM_BIND flow in `msm_ioctl_vm_bind()`: parse ops, count prealloc pages, lock VM/objects with `drm_exec`, pin BOs, prepare state-machine changes, arm the scheduler job, export/output fences, attach kernel fences to BOs, and enqueue on the VM_BIND scheduler entity.
- Robustness features: `vm_log()` records VM operations in a ring buffer; `msm_gem_vm_unusable()` marks the VM dead and dumps the log when page-table updates partially fail; unmanaged VMs have a prealloc throttle.
- Dependencies/integration: uses DRM GPUVM, DRM scheduler, MSM MMU ops, syncobj helpers, LRU pinning, and fault/hang recovery via `vm->unusable`.
- Risks/study notes: partial VM update failures intentionally poison the VM; managed and unmanaged VMs have materially different locking rules; correctness depends on careful object ref ownership across async unmaps/remaps.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_gpu.c`
- Purpose: core GPU runtime for power management, submission/retirement, hangcheck/recovery, crashstate capture, perf counter sampling, ringbuffer setup, and overall GPU object init/cleanup.
- Power path: `msm_gpu_pm_resume()` enables regulators/clocks/AXI, resumes devfreq, and marks HW reinit needed; suspend performs the reverse and increments `suspend_count`; `msm_gpu_hw_init()` lazily runs generation-specific `hw_init`.
- Submission/retirement: `msm_gpu_submit()` places a submit on a ring, increments active submit accounting, starts devfreq activity, and calls backend `submit`; `retire_submits()` / `retire_submit()` consume signaled `hw_fence`s, accumulate per-context elapsed time/cycles from ring memptr stats, drop BO refs, and idle runtime PM/devfreq when active work reaches zero.
- Fault handling: `recover_worker()` finds the offending submit, increments queue or VM fault counters, optionally marks VM_BIND VMs unusable, records a coredump-style crash state, advances fences to retire the hung job, calls backend recovery, then replays remaining submits while dropping jobs from unusable VMs.
- Crashstate capture: under `CONFIG_DEV_COREDUMP`, state includes kernel/module/time metadata, optional task info, VM logs, BO snapshots, and IOMMU page table walk data.
- Perf counters/devfreq support: `update_hw_cntrs()`, `update_sw_cntrs()`, and public start/stop/sample entry points support debugfs profiling and devfreq busyness accounting.
- Init/cleanup: `msm_gpu_init()` creates the worker thread, maps MMIO, requests IRQ, gets regulators/clocks, initializes devfreq, creates the GPU VM, allocates memptrs BO, and instantiates ringbuffers; cleanup tears all of that down.
- Risks/study notes: recovery logic mutates fence state to force retirement; crash capture and replay assume submit lists/ring state stay coherent under faults; PM sequencing must match hardware expectations closely.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_gpu.h`
- Purpose: main shared header for MSM GPU driver state, backend hooks, submitqueue/context structures, crashstate data, ring priority mapping, and helper inlines.
- Key abstractions: `struct msm_gpu_funcs` defines generation/backend hooks for PM, submit, IRQ, recovery, VM creation, freq control, progress detection, crashstate capture, and optional debugfs/show helpers.
- Core state: `struct msm_gpu` holds MMIO/IRQ, rings, worker threads, PM resources, devfreq state, fault/crash accounting, global VM, perf counters, and capability flags like `hw_apriv` and `allow_relocs`.
- Userspace scheduling model: `struct msm_context` owns per-file VM, queue list, per-ring/per-priority scheduler entities, sysprof settings, comm/cmdline overrides, and cumulative timing; `struct msm_gpu_submitqueue` maps userspace queue IDs to ring/scheduler entities and fence ID space.
- Important helpers: `msm_context_is_vmbind()` selects VM_BIND behavior; `msm_gpu_convert_priority()` maps a flat userspace priority onto `(ring_nr, drm_sched_priority)`; `check_apriv()` conditionally adds `MSM_BO_MAP_PRIV`.
- Integration role: this header is the contract tying together submit, ringbuffer, VM, devfreq, and fault-recovery code.
- Risks/study notes: many invariants are only documented in comments; several helpers depend on external locking (`gpu->lock`, queue locks, reservation locks) rather than enforcing it.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_gpu_devfreq.c`
- Purpose: GPU devfreq integration for frequency scaling, boost, and idle clamping.
- Important symbols: `msm_devfreq_target()` applies governor-selected OPPs, but if the GPU is idle it only updates `df->idle_freq`; `msm_devfreq_get_dev_status()` reports total/busy time from `gpu_busy()` sampling; `msm_devfreq_profile` uses `simple_ondemand` with 50 ms polling.
- Idle/active handling: `msm_devfreq_idle()` schedules `idle_work`, which optionally clamps hardware to minimum while preserving a shadow `idle_freq`; `msm_devfreq_active()` cancels that transition, restores the saved target frequency, and may temporarily boost if the GPU was idle long enough to confuse governor utilization.
- Boosting: `msm_devfreq_boost()` raises a PM QoS min-frequency request for one polling interval; note the explicit Hz-to-kHz conversion for PM QoS.
- Initialization: sets governor thresholds in `priv->gpu_devfreq_config`, registers the devfreq device, optional cooling device, and two hrtimer-backed worker jobs.
- Dependencies/integration: driven by `msm_gpu_submit()`/retire active-idle transitions and PM resume/suspend hooks; relies on backend `gpu_busy`, optional `gpu_get_freq`/`gpu_set_freq`, and OPP tables.
- Risks/study notes: dual locking exists (`df->lock` plus `df->devfreq->lock`); shadow-frequency behavior is subtle and easy to misunderstand when reading stats or debugging governor decisions.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_gpu_trace.h`
- Purpose: defines ftrace tracepoints for MSM GPU submission, retirement, frequency changes, shrinker activity, suspend/resume, preemption, MMU prealloc cleanup, and register access.
- Key events: `msm_gpu_submit`, `msm_gpu_submit_flush`, `msm_gpu_submit_retired`, `msm_gpu_freq_change`, `msm_gem_shrink`, `msm_gem_purge_vmaps`, `msm_mmu_prealloc_cleanup`, and `msm_gpu_regaccess`.
- Integration role: these tracepoints are consumed throughout submit, shrinker, devfreq, MMU, and power-management paths for runtime observability without altering control flow.
- ABI/build relevance: standard Linux `TRACE_EVENT` header pattern with `TRACE_INCLUDE_PATH ../../drivers/gpu/drm/msm` and a separate C file to instantiate tracepoints.
- Study notes: `msm_gpu_freq_change` deliberately reports MHz rather than raw Hz; shrinker tracing breaks reclaim into purge/evict/active variants.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_gpu_tracepoints.c`
- Purpose: tracepoint instantiation unit.
- Contents: includes minimal type dependencies, sets `CREATE_TRACE_POINTS`, and includes `msm_gpu_trace.h`.
- Integration role: required by the Linux tracepoint build pattern so the macros in the header emit storage/registration code exactly once.
- Study notes: no logic here; it exists to satisfy tracepoint linkage.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_io_utils.c`
- Purpose: common utility helpers for clock lookup, register mapping, timer-backed worker dispatch, and interconnect path lookup.
- Important symbols: `msm_clk_bulk_get_clock()` and `msm_clk_get()` support both modern and legacy clock naming; `_msm_ioremap()` wraps platform resource lookup plus `devm_ioremap`; `msm_hrtimer_work_init()` and `msm_hrtimer_queue_work()` bridge hrtimers to `kthread_work`.
- `msm_icc_get()` first tries `of_icc_get()` on the device, then falls back to the parent MDSS device if the child node has no interconnects.
- Integration role: reused across GPU, KMS, MDSS, and devfreq code to standardize platform-resource handling.
- Risks/study notes: `_msm_ioremap()` uses `devm_ioremap` rather than `devm_ioremap_resource`, so resource reservation semantics depend on the caller’s setup; legacy clock fallback emits a warning.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_iommu.c`
- Purpose: MSM IOMMU/MMU backend, including generic domain attachment, per-process page-table creation for GPU VM_BIND/private VMs, PRR sparse mappings, TLB flush hooks, and GPU/display fault plumbing.
- Core types: `struct msm_iommu` wraps a top-level `iommu_domain`; `struct msm_iommu_pagetable` wraps an `io_pgtable_ops` TTBR0 pagetable with custom alloc/free support and prealloc accounting.
- Mapping logic: `calc_pgsize()` chooses the largest compatible page size; `msm_iommu_pagetable_map()` iterates S/G entries and maps them through io-pgtable ops; `msm_iommu_pagetable_map_prr()` maps a shared zero page for `MAP_NULL` sparse regions; unmap loops continue after partial failures to reduce dangling mappings.
- VM_BIND support: unmanaged pagetables install custom `alloc`/`free`, force PAGE_SIZE granularity, and use a kmem_cache-backed prealloc pool (`prealloc_count`, `prealloc_allocate`, `prealloc_cleanup`) so async pgtable updates do not allocate in the execution path.
- Initialization details: `msm_iommu_pagetable_create()` clones TTBR1 config from the arm-smmu/qcom hook, converts it to TTBR0, installs custom TLB ops, and on the first pagetable enables TTBR0 plus PRR support in the adreno SMMU private hook.
- Fault path: GPU faults optionally retrieve richer `adreno_smmu_fault_info` and forward to the driver’s registered handler; display faults use a simpler handler.
- Integration role: MMU backend for both render VMs and display scanout VMs; tightly coupled to qcom arm-smmu private callbacks and VM_BIND logic.
- Risks/study notes: several behaviors rely on arm-smmu/qcom private hooks existing; unmanaged VMs deliberately restrict page size to 4K to make remap/unmap semantics safe; ASID handling is intentionally simplified.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_kms.c`
- Purpose: top-level KMS glue for DRM mode_config setup, IRQ install/uninstall, deferred vblank enable/disable work, display VM creation, and lifecycle entry points used by the platform driver.
- Important symbols: `mode_config_funcs` / `_helper_funcs` wire atomic helpers; `msm_irq_install()` requests the KMS IRQ around backend pre/post hooks; `vblank_ctrl_queue_work()` defers backend vblank toggles onto `kms->wq`.
- Display VM: `msm_kms_init_vm()` chooses the IOMMU device (MDP or MDSS), creates a display MMU via `msm_iommu_disp_new()`, creates a kernel-managed GPUVM for scanout, and installs a fault handler that snapshots display state once per attach.
- Initialization flow: `msm_drm_kms_init()` removes conflicting framebuffers, initializes snapshot support, calls `priv->kms_init()`, runs backend `hw_init`, creates per-CRTC event kthreads, initializes vblank, installs IRQs, and resets mode_config.
- Uninit/shutdown: flushes pending vblank work before uninstalling IRQs, destroys event workers, tears down snapshot support, and calls backend destroy.
- Dependencies/integration: sits between DRM core and generation-specific display backends in `kms->funcs`, plus MDSS/IOMMU helpers.
- Risks/study notes: correctness depends on ordering around queued vblank work and IRQ uninstall; failure cleanup in `msm_drm_kms_init()` relies on caller-side higher-level teardown.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_kms.h`
- Purpose: KMS interface header defining backend hooks, per-CRTC timer/thread helpers, and common `msm_kms` state.
- Key abstraction: `struct msm_kms_funcs` is the display-backend vtable for HW init, IRQ control, vblank control, atomic commit phases, pixel clock rounding, snapshot capture, destroy, and optional debugfs.
- State layout: `struct msm_kms` stores the backend, display sub-block handles (`hdmi`, `dsi`, `dp`), IRQ state, scanout VM, snapshot worker state, async-commit pending timers, ordered workqueue, and per-CRTC event threads.
- Inline helpers: `msm_kms_init()` allocates the ordered workqueue and initializes pending timers; `msm_kms_destroy()` tears timers/workqueue down. Macros help iterate only selected CRTCs by bitmask.
- Build/config role: wrapped in `#ifdef CONFIG_DRM_MSM_KMS`; when disabled, public init/uninit helpers become no-ops or `-ENODEV`.
- Study notes: comments around async commit semantics are important; cleanup state must tolerate multiple prepares before a flush/complete.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_mdss.c`
- Purpose: platform driver for the top-level Qualcomm MDSS display block, handling clock/interconnect enablement, chained interrupt demux, UBWC decoder programming, runtime PM, reset, and child-device population.
- Important symbols: `struct msm_mdss` holds MDSS MMIO, clocks, interconnect paths, IRQ domain, UBWC config, and mode flags; `_msm_mdss_irq_domain_add()` creates a 32-entry linear IRQ domain; `msm_mdss_irq()` demultiplexes top-level interrupt status bits into child IRQs.
- Bandwidth/power path: `msm_mdss_enable()` raises minimum interconnect bandwidth before enabling clocks, optionally programs UBWC decoder registers based on SoC-specific config, and `msm_mdss_disable()` unwinds bandwidth and clocks.
- UBWC setup: multiple helpers program different decoder generations (`_20`, `_30`, `_40`, `_50`) from `qcom_ubwc_cfg_data`.
- Probe flow: reset block, map MMIO, parse ICC paths and clocks, install chained IRQ handler/domain, enable runtime PM, then populate child devices from DT.
- Config data: `of_device_id mdss_dt_match` maps compatibles to `reg_bus_bw` presets; MDP5 uses a special limited clock list.
- Risks/study notes: top-level IRQ masking only updates an in-memory bitmask here, so actual child masking behavior depends on child handlers/register programming; UBWC setup is hardcoded and version-sensitive.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_mmu.h`
- Purpose: shared MMU abstraction for MSM render/display address spaces.
- Important symbols: `struct msm_mmu_funcs` defines detach, prealloc, map/unmap, destroy, and stall-control hooks; `struct msm_mmu_prealloc` tracks reserved page-table pages for async VM updates; `struct msm_mmu` stores the backend vtable, fault handler callback, type, and currently active prealloc pool.
- Types: `enum msm_mmu_type` distinguishes legacy GPUMMU, generic IOMMU, and per-process IOMMU pagetable objects.
- Integration role: consumed by VM code (`msm_gem_vma.c`), GPU setup, KMS display VM setup, and the IOMMU backend implementation.
- Study notes: `msm_mmu->prealloc` is transient state, meant to be valid only while a VM_BIND job executes under `mmu_lock`.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_perf.c`
- Purpose: debugfs performance sampler that streams periodic GPU busy/perfcounter data to userspace.
- Build/config: only compiled under `CONFIG_DEBUG_FS`.
- Important symbols: `struct msm_perf_state` stores open/read state and a small output buffer; `wait_sample()` enforces a `HZ/4` sample period; `refill_buf()` prints either a header row or a sampled data row using `msm_gpu_perfcntr_sample()`.
- File operations: `perf_open()` ensures single-open semantics and starts GPU perf counters; `perf_read()` blocks until data is available and refills as needed; `perf_release()` stops sampling.
- Integration role: lightweight profiling surface for `/sys/kernel/debug/dri/<minor>/perf`, driven by `msm_gpu_perfcntr_*()` in `msm_gpu.c`.
- Risks/study notes: single-reader only; sampling is serialized by `read_lock`; output format is plain text and intended for human/tools tailing rather than a stable machine ABI.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_rd.c`
- Purpose: debugfs capture of ring/submit state in the freedreno “rd” dump format, both continuous (`rd`) and hang-triggered (`hangrd`).
- Build/config: only active under `CONFIG_DEBUG_FS`; module param `rd_full` toggles full-buffer snapshots instead of mostly command buffers.
- Important symbols: `enum rd_sect_type` defines the dump record types; `struct msm_rd_state` owns a fixed-size circular buffer, waitqueue, and locks; `rd_write_section()` emits typed records.
- Runtime behavior: `rd_open()` resets the FIFO and writes GPU ID / chip ID records; `msm_rd_dump_submit()` serializes an offending or normal submit, emitting metadata, BO GPU addresses, optional buffer contents, and command stream address records.
- VM_BIND awareness: for userspace-managed VMs it walks all VMAs in the VM, skipping `MAP_NULL` regions and honoring `MSM_VMA_DUMP`; non-VM_BIND submits dump `submit->bos[]` and command buffers.
- Integration role: used during normal submit logging and in hang recovery paths (`msm_gpu.c`) to preserve context for offline GPU crash analysis.
- Risks/study notes: ring buffer is tiny (`BUF_SZ 512`) and producer blocks if readers do not drain it; correctness relies on callers holding required locks for VMA traversal and buffer access.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_ringbuffer.c`
- Purpose: ringbuffer object creation/destruction and DRM scheduler backend for actual GPU submit execution.
- Important symbols: module param `num_hw_submissions` sets scheduler credit limit; `msm_job_run()` initializes the hardware fence, clears BO active pinning under the LRU lock, serializes on `gpu->lock`, no-ops submits from closed contexts, and calls `msm_gpu_submit()`.
- Scheduler integration: `msm_sched_ops` exposes `run_job` and `free_job`; `msm_job_free()` performs scheduler cleanup and drops the submit ref.
- `msm_ringbuffer_new()` allocates the ring BO in the GPU VM, initializes scheduler state, creates the in-flight submit list/spinlocks, and allocates a fence context tied to the ring memptr fence slot.
- Integration role: per-ring execution engine sitting between the generic DRM GPU scheduler and backend-specific submit methods.
- Risks/study notes: `msm_job_run()` temporarily zeroes `submit->nr_cmds` for closed contexts but restores it after backend submit; the real ring write logic is backend-specific and not in this file.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_ringbuffer.h`
- Purpose: ringbuffer data structures, memptr layout, and a minimal command emission helper.
- Important structures: `struct msm_rbmemptrs` is the shared memory block written/read by CPU and GPU, including `rptr`, fence values, optional BV fields, submit stats, and TTBR/context fields; `struct msm_ringbuffer` holds scheduler state, ring BO pointers, in-flight submits list, fence context, hangcheck progress data, and preemption bookkeeping.
- Macros: `rbmemptr()` / `rbmemptr_stats()` compute GPU addresses of memptr fields; constants define ring size and submit stat slots.
- Helper: `OUT_RING()` writes one dword into the CPU-side ring shadow and wraps at the ring end.
- Integration role: shared contract for backend GPU code, submit/retire logic, hangcheck, and statistics collection.
- Study notes: comments document that `submits` only tracks jobs already written into hardware, not everything queued in DRM scheduler.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_submitqueue.c`
- Purpose: create/manage userspace submitqueues and per-file scheduling entities, plus sysprof state tracking.
- Important symbols: `msm_context_set_sysprof()` updates runtime PM and `gpu->sysprof_active` refcounts based on userspace sysprof mode; `get_sched_entity()` lazily creates one DRM scheduler entity per `(ring, priority, drm_file)` combination.
- Queue lifecycle: `msm_submitqueue_create()` validates flags/priority, creates either a normal queue or a dedicated VM_BIND queue with its own entity, initializes `fence_idr` and locking, and links it into `ctx->submitqueues`; `msm_submitqueue_close()` flushes VM_BIND entities, unlinks queues, and closes the VM.
- Query/remove: `msm_submitqueue_query()` currently supports only `MSM_SUBMITQUEUE_PARAM_FAULTS`; `msm_submitqueue_remove()` forbids deleting default queue `id==0`.
- Integration role: userspace-visible queue abstraction used by submit and VM_BIND ioctls for ordering, prioritization, and fault tracking.
- Risks/study notes: queue creation has special cases around preemption and VM_BIND; context teardown assumes no more user ioctls will arrive and therefore skips heavy locking in `msm_submitqueue_close()`.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_syncobj.c`
- Purpose: helpers to translate MSM syncobj UAPI arrays into DRM scheduler dependencies and post-submit syncobj updates.
- Input deps: `msm_syncobj_parse_deps()` copies each `drm_msm_syncobj` from userspace, validates timeline support and flags, adds the dependency to the scheduler job, and optionally returns syncobjs that must be reset after submission.
- Output deps: `msm_syncobj_parse_post_deps()` copies output syncobj descriptors, validates flags, allocates timeline chain nodes when needed, and resolves syncobj handles.
- Completion handling: `msm_syncobj_reset()` clears requested input syncobjs; `msm_syncobj_process_post_deps()` either adds a timeline point or replaces the syncobj fence with the submit fence.
- Integration role: shared by both GEM submit and VM_BIND ioctl paths.
- Risks/study notes: user copy uses `min(syncobj_stride, sizeof(syncobj_desc))`, so short strides are accepted but leave trailing fields zeroed; callers must free returned arrays and any allocated chains.

## `sources/bpf-next/drivers/gpu/drm/msm/msm_syncobj.h`
- Purpose: declarations for MSM syncobj helper routines and the small post-dependency descriptor type.
- Important symbols: `struct msm_syncobj_post_dep` carries target syncobj, optional timeline point, and optional `dma_fence_chain`.
- Integration role: included by submit and VM_BIND code to share syncobj parsing/update helpers.
- Study notes: thin header; most behavior lives in `msm_syncobj.c`.
