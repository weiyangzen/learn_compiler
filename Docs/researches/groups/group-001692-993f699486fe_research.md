## `sources/bpf-next/drivers/gpu/drm/i915/i915_reg.h`
- Purpose: central MMIO register catalog for i915 GT/display/firmware interaction; this excerpt spans reset, stolen-memory, IOSF sideband, fence registers, ring bases, HECI/GSC, interrupt blocks, clock gating, power/perf and vGPU-related registers.
- Important symbols/config: `_MMIO(...)`-wrapped register constants, generation/platform-specific masks (`GEN6_`, `GEN11_`, `MTL_`, `XEHP_`), ring base constants (`RENDER_RING_BASE`, `GEN11_BSD*_RING_BASE`, `MTL_GSC_RING_BASE`), grouped IRQ descriptors via `I915_IRQ_REGS(...)`, and the style-guide block documenting naming/bitfield conventions.
- Dependencies/integration: depends on [`i915_reg_defs.h`](#sourcesbpf-nextdriversgpudrmi915i915_reg_defsh) for typed register wrappers and on `display/intel_display_reg_defs.h` plus `drm/intel/reg_bits.h` macros transitively for bitfield helpers. Consumed by uncore/register access code and engine/display/firmware subsystems.
- Risks/study notes: highly generation-sensitive; wrong macro choice can silently program the wrong offset/bit layout. The file intentionally mixes older raw shift/mask style with newer `REG_BIT/REG_GENMASK/REG_FIELD_PREP` style, so readers should not “normalize” semantics by assumption.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_reg_defs.h`
- Purpose: lightweight typed wrapper layer for register offsets and common register tuples.
- Important symbols/config: `i915_reg_t`, `i915_mcr_reg_t`, `_MMIO()`, `MCR_REG()`, `INVALID_MMIO_REG`, `_Generic` accessor `i915_mmio_reg_offset()`, equality/validity helpers, `struct i915_irq_regs` and `struct i915_error_regs`.
- Dependencies/integration: includes `drm/intel/pick.h` and `drm/intel/reg_bits.h`; used by register definition headers to keep offsets type-safe and to package IMR/IER/IIR and EMR/EIR sets.
- Risks/study notes: type safety is only offset-level; these wrappers do not encode access domain or side effects. `i915_mmio_reg_valid()` treats offset `0` as invalid by convention.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_request.c`
- Purpose: core lifecycle implementation for GPU requests/fences: allocation, submission, dependency wiring, retirement, waiting, error marking, watchdogs, and debug display.
- Important symbols/config: `i915_fence_ops`, `__i915_request_create()`, `__i915_request_submit()/unsubmit()`, `i915_request_retire()`, `i915_request_wait_timeout()`, semaphore emission (`__emit_semaphore_wait()`), execute-callback path (`execute_cb`, `__await_execution()`), watchdog helpers, slab caches `slab_requests`/`slab_execute_cbs`.
- Dependencies/integration: tightly coupled to `intel_context`, `intel_engine`, `intel_timeline`, `i915_sw_fence`, scheduler nodes, RPS boosting, breadcrumbs, ring emission, and tracepoints. Uses dma-fence as public synchronization surface and i915_sw_fence for internal phase ordering.
- Risks: heavy concurrency/RCU assumptions. Allocation intentionally avoids zeroing because lockless RCU lookups may see recycled request memory. Active/submit/complete states are split across SW fence state, dma-fence flags, HW seqno, and engine lists; incorrect ordering here risks UAF, missed wakeups, or false completion.
- Study notes: good reading path is `i915_request_create()` → `__i915_request_commit()` → `i915_request_add()` → `submit_notify()`/`__i915_request_submit()` → `i915_request_retire()`. Pay special attention to comments around virtual engines, preempt-to-busy, and semaphore fallback heuristics.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_request.h`
- Purpose: request object definition and fast-path inline state helpers.
- Important symbols/config: `struct i915_request`, fence flag enum (`I915_FENCE_FLAG_ACTIVE`, `..._PQUEUE`, `..._INITIAL_BREADCRUMB`, `..._BOOST`, etc.), request wait flags (`I915_WAIT_INTERRUPTIBLE`, `I915_WAIT_PRIORITY`, `I915_WAIT_ALL`), `RQ_TRACE`, reference helpers, state helpers (`i915_request_started/completed/is_active/is_ready/is_running`).
- Dependencies/integration: pulls together GEM context, engine, timeline, scheduler, selftest, SW fence, and VMA resource types. This is the central interface shared by submission, retirement, scheduling, sync, and debugging code.
- Risks: many helpers rely on specific locking contexts or RCU protection (`i915_request_timeline()`, `hwsp_seqno()` access). The struct is explicitly reused via `SLAB_TYPESAFE_BY_RCU`; fields must be reinitialized carefully and cannot be assumed zeroed.
- Study notes: the comments are unusually valuable; they explain why multiple fence phases exist and why “started”, “active”, and “completed” are distinct.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_scatterlist.c`
- Purpose: scatter-gather utilities for trimming tables and synthesizing refcounted `sg_table`s from DRM MM nodes or buddy allocations.
- Important symbols/config: `i915_sg_trim()`, `i915_refct_sgt_init()`, `i915_rsgt_from_mm_node()`, `i915_rsgt_from_buddy_resource()`, private release callback `i915_refct_sgt_release()`.
- Dependencies/integration: depends on Linux SG APIs, DRM MM nodes, GPU buddy blocks, and the i915 TTM buddy resource wrapper. These helpers bridge allocator metadata into DMA/GTT mapping-friendly SG tables.
- Risks: segment construction must respect `UINT_MAX`/DMA segment limits and `page_alignment`; miscalculation would produce invalid DMA lengths or overflow entry counts. Both constructors rely on contiguous-range coalescing and then trim unused preallocated entries.
- Study notes: the two constructors are structurally parallel; compare them to understand how i915 abstracts over DRM MM versus buddy allocator backing.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_scatterlist.h`
- Purpose: SG iteration helpers plus refcounted SG-table type declarations.
- Important symbols/config: `struct sgt_iter`, `__sgt_iter()`, `__sg_next()`, iterator macros `__for_each_sgt_daddr`, `__for_each_daddr_next`, `for_each_sgt_page`, size helpers `i915_sg_dma_sizes()` and `i915_sg_segment_size()`, `struct i915_refct_sgt` and its get/put/init helpers.
- Dependencies/integration: wraps Linux scatterlist and DMA APIs; Xen PV handling in `i915_sg_segment_size()` is notable because it constrains maximum safe segment size for this driver’s DMA assumptions.
- Risks: iterator macros assume page-sized stepping/alignment semantics; misuse with partial-page expectations would be wrong. Xen PV special-casing documents a real coherency/bounce-buffer limitation.
- Study notes: `i915_refct_sgt` is a generic ownership wrapper, not just a table; callers should track `size` and `ops->release` semantics.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_scheduler.c`
- Purpose: dependency-graph aware priority scheduler support for requests.
- Important symbols/config: global `schedule_lock`, per-engine priolist lookup `i915_sched_lookup_priolist()`, priority propagation core `__i915_schedule()`, dependency management (`i915_sched_node_add_dependency()`, `i915_sched_node_fini()`), scheduler object lifecycle `i915_sched_engine_create()` and module init/exit.
- Dependencies/integration: operates on `i915_sched_node` embedded in requests, uses engine `sched_engine` callbacks (`schedule`, `kick_backend`, `bump_inflight_request_prio`), and feeds backend submission queues.
- Risks: priority propagation walks a potentially large DAG and relies on lock ordering between `schedule_lock` and per-engine locks, including unstable virtual-engine ownership. Allocation failure for priolists degrades behavior by disabling priolist scheduling (`no_priolist`) and reverting toward FIFO.
- Study notes: the non-recursive DFS comment explains the core algorithm well; this file manages dependency-aware reprioritization, not full execution itself.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_scheduler.h`
- Purpose: public scheduler helpers and lightweight inline lifecycle/locking utilities.
- Important symbols/config: priolist iteration macros, dependency APIs, `i915_schedule()`, priolist free helpers, scheduler-engine refcount helpers, emptiness/reset helpers, BH-safe active-lock helpers around tasklets, debug display entrypoint `i915_request_show_with_schedule()`.
- Dependencies/integration: fronts the types in [`i915_scheduler_types.h`](#sourcesbpf-nextdriversgpudrmi915i915_scheduler_typesh) and the backend tasklet abstraction in `i915_tasklet.h`.
- Risks/study notes: `i915_sched_engine_active_lock_bh()` disables local softirqs before taking the tasklet lock; callers must pair it correctly to avoid deadlock or latency spikes.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_scheduler_types.h`
- Purpose: core scheduler data structures for request attributes, dependency edges, and scheduling engines.
- Important symbols/config: `struct i915_sched_attr` (`priority`), `struct i915_sched_node` (lists of signalers/waiters, link, flags, semaphore mask), `struct i915_dependency` (edge metadata including `I915_DEPENDENCY_EXTERNAL/WEAK`), `struct i915_sched_engine` (RB-tree queue, tasklet, callbacks, priolist state).
- Dependencies/integration: embedded into `i915_request`; callback slots let different submission backends share the same dependency/priority machinery.
- Risks: flags mix dependency semantics and state propagation (`I915_SCHED_HAS_EXTERNAL_CHAIN`), so incorrect propagation can disable semaphore optimizations or change error semantics.
- Study notes: the long comment frames the scheduler as a DAG-maintenance system plus minimal backend timeslicing, which is the right mental model.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_selftest.h`
- Purpose: build-time/runtime selftest interface definitions and helper macros.
- Important symbols/config: `struct i915_selftest`, test entrypoints (`i915_mock_selftests`, `i915_live_selftests`, `i915_perf_selftests`), `struct i915_subtest`, `i915_subtests()/i915_live_subtests()/intel_gt_live_subtests()`, `I915_SELFTEST_DECLARE/ONLY/EXPORT`.
- Dependencies/integration: conditionally exposes declarations from selftest headers and injects selftest-only fields into production structs via macros.
- Risks: code using `I915_SELFTEST_DECLARE()` or `I915_SELFTEST_ONLY()` changes struct layout/behavior across configs; readers must keep `CONFIG_DRM_I915_SELFTEST` in mind.
- Study notes: this header is the switchboard for optional mock/live/perf test plumbing, not test logic itself.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_sw_fence.c`
- Purpose: internal N:M software-fence implementation for asynchronous dependency chaining and completion fan-out.
- Important symbols/config: fence debug-object support, completion path `__i915_sw_fence_complete()`, await helpers for SW fences and dma-fences, DAG cycle checking under `CONFIG_DRM_I915_SW_FENCE_CHECK_DAG`, timer-backed async dma-fence waits, reservation wait aggregation.
- Dependencies/integration: underpins `i915_request` submit/semaphore phases and `dma_fence_work`; bridges kernel wait queues with dma-fence callbacks and optional timeout/error propagation.
- Risks: correctness depends on pending-count transitions (`1` initial, `0` signaled, `-1` done), waitqueue mutation, and recursion avoidance via continuation lists. The code supports both sleeping and atomic allocation paths; fallback behavior differs materially.
- Study notes: distinguish `signaled` from `done`: signaled means completion in progress or complete, done means wakeup/free phase finished. The timer-backed dma-fence await path is important for external-fence robustness.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_sw_fence.h`
- Purpose: public interface for software fences.
- Important symbols/config: `struct i915_sw_fence`, `enum i915_sw_fence_notify`, init/reinit/commit APIs, await APIs for SW fence / dma-fence / reservation, state helpers `i915_sw_fence_signaled()` and `i915_sw_fence_done()`, `i915_sw_fence_set_error_once()`.
- Dependencies/integration: used broadly inside i915 for internal phase sequencing where dma-fence is too heavyweight or externally visible.
- Risks/study notes: callback `fn` is mandatory; callers must understand that `commit()` both activates and completes the initial self-reference, so outstanding awaits control eventual callback timing.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_sw_fence_work.c`
- Purpose: adapts `i915_sw_fence` chaining into a `dma_fence`-backed deferred work item.
- Important symbols/config: `fence_notify()`, `fence_work()`, `fence_complete()`, local `fence_ops`, `dma_fence_work_init()`, `dma_fence_work_chain()`.
- Dependencies/integration: combines `i915_sw_fence`, `dma_fence`, and kernel workqueues so completion of prerequisite fences can trigger synchronous or queued follow-up work while exposing a dma-fence to callers.
- Risks: reference handling is subtle: the work path grabs/releases fence refs around queued execution, and `FENCE_FREE` from the SW fence also drops a dma-fence ref. Misordering here would leak or UAF.
- Study notes: if `DMA_FENCE_WORK_IMM` is set, work executes inline in the notifier path rather than through `system_dfl_wq`.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_sw_fence_work.h`
- Purpose: declarations for dma-fence-backed work items chained by SW fences.
- Important symbols/config: `struct dma_fence_work_ops`, `struct dma_fence_work`, `DMA_FENCE_WORK_IMM`, init/chain APIs, `dma_fence_work_commit()` and `dma_fence_work_commit_imm()`.
- Dependencies/integration: thin convenience layer over [`i915_sw_fence.h`](#sourcesbpf-nextdriversgpudrmi915i915_sw_fenceh) and kernel workqueues.
- Risks/study notes: `commit_imm()` is only safe before publication and while no other thread can add async waits; the comment explicitly warns about wrong-context execution otherwise.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_switcheroo.c`
- Purpose: vga_switcheroo integration for dual-GPU power switching.
- Important symbols/config: `i915_switcheroo_set_state()`, `i915_switcheroo_can_switch()`, static `i915_switcheroo_ops`, register/unregister helpers.
- Dependencies/integration: interacts with PCI power state, display-device presence checks, and driver suspend/resume switcheroo hooks.
- Risks: `open_count` access is intentionally racy per comment; switching is blocked only when no userspace opens are observed. Power-state transitions depend on display initialization already having completed.
- Study notes: this is narrow glue code; it does not implement switching policy, only the i915 client callbacks.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_switcheroo.h`
- Purpose: minimal public interface for switcheroo registration.
- Important symbols/config: `i915_switcheroo_register()` and `i915_switcheroo_unregister()`.
- Dependencies/integration: included by driver init/teardown code.
- Risks/study notes: none beyond lifecycle ordering with driver registration.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_syncmap.c`
- Purpose: custom radix-like cache mapping fence context IDs to latest synchronized seqno, used to suppress redundant synchronization.
- Important symbols/config: `struct i915_syncmap` (private), `i915_syncmap_init()`, `i915_syncmap_is_later()`, `i915_syncmap_set()`, `i915_syncmap_free()`, branching constants `KSYNCMAP`, `SHIFT`, `MASK`.
- Dependencies/integration: used by timeline/request dependency code to remember per-foreign-context sync points more compactly than generic trees while exploiting locality.
- Risks: this is a custom mutable tree with parent pointers and flexible arrays; prefix/height calculations must stay exact. Seqno comparison uses signed wraparound semantics (`seqno_later()`), so callers must feed monotonically comparable values.
- Study notes: the header comment and example are the key to understanding the structure; cached root movement toward the most recently used leaf is an optimization worth remembering.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_syncmap.h`
- Purpose: public declarations for the syncmap API.
- Important symbols/config: opaque `struct i915_syncmap`, `KSYNCMAP`, init/set/query/free functions.
- Dependencies/integration: lightweight header used by timeline/request synchronization code.
- Risks/study notes: semantics are “latest waited seqno per foreign context”, not a generic map.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_sysfs.c`
- Purpose: sysfs setup/teardown, mainly L3 parity remap binary attributes and GT/error subdirectories.
- Important symbols/config: `kdev_minor_to_i915()`, `l3_access_valid()`, `i915_l3_read()/write()`, bin attributes `dpf_attrs` and `dpf_attrs_1`, `i915_setup_sysfs()`, `i915_teardown_sysfs()`.
- Dependencies/integration: uses DRM minor/device wiring, context list locking, GT sysfs creation, engine sysfs setup, and GPU error sysfs helpers.
- Risks: L3 parity remap writes allocate/replace shared remap buffers under `i915->gem.contexts.lock`; updates are deferred until context switch, not applied immediately. Access is restricted to platforms with L3 DPF and aligned u32 offsets.
- Study notes: slice handling is encoded in `bin_attribute.private`; only slice 1 gets a separate attribute when `NUM_L3_SLICES(dev_priv) > 1`.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_sysfs.h`
- Purpose: sysfs helper declarations.
- Important symbols/config: `kdev_minor_to_i915()`, `i915_setup_sysfs()`, `i915_teardown_sysfs()`.
- Dependencies/integration: used during device bring-up and teardown.
- Risks/study notes: trivial interface header.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_tasklet.h`
- Purpose: small tasklet-state helper wrappers.
- Important symbols/config: `tasklet_lock()`, `tasklet_is_locked()`, `__tasklet_disable_sync_once()`, `__tasklet_is_enabled()`, `__tasklet_enable()`, `__tasklet_is_scheduled()`.
- Dependencies/integration: scheduler/backend code uses these to coordinate tasklet-driven submission paths.
- Risks: these helpers expose tasklet internals (`state`, `count`); misuse outside expected contexts can break tasklet synchronization assumptions.
- Study notes: `__tasklet_disable_sync_once()` increments disable count and only waits if transitioning from enabled.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_timer_util.c`
- Purpose: tiny timer convenience layer using `expires == 0` as a canceled-state sentinel.
- Important symbols/config: `cancel_timer()` and `set_timer_ms()`.
- Dependencies/integration: depends on kernel timer API and the companion header’s `timer_active()/timer_expired()` helpers.
- Risks: semantic choice that “inactive” means `expires == 0`; callers must not repurpose `expires`. `set_timer_ms()` preserves the sentinel by forcing minimum expiry of `1`.
- Study notes: the barrier before reading `jiffies` is there to avoid compiler reordering, not runtime locking.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_timer_util.h`
- Purpose: declarations and sentinel-based timer state helpers.
- Important symbols/config: `cancel_timer()`, `set_timer_ms()`, `timer_active()`, `timer_expired()`.
- Dependencies/integration: lightweight helper header for timer users inside i915.
- Risks/study notes: `timer_active()` does not mean kernel `timer_pending()`; it only checks the i915 sentinel convention.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_trace.h`
- Purpose: tracepoint definitions for object lifecycle, VMA binds, evictions, requests, waits, contexts, and optional low-level engine/GUC events.
- Important symbols/config: numerous `TRACE_EVENT`/`DEFINE_EVENT` blocks, especially `i915_request_*`, `intel_context_*`, `i915_gem_*`, plus low-level tracepoint stubs compiled out when `CONFIG_DRM_I915_LOW_LEVEL_TRACEPOINTS` is disabled.
- Dependencies/integration: consumes many core i915 types and fields directly; `CREATE_TRACE_POINTS` is instantiated separately in `i915_trace_points.c`.
- Risks: tracepoint payloads read live fields that may be racy by design; comments note some of that. Any field/layout changes in core structs can silently break trace usefulness or compileability.
- Study notes: this file doubles as lightweight observability documentation for request/context state transitions.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_trace_points.c`
- Purpose: single translation unit that instantiates the tracepoints defined in `i915_trace.h`.
- Important symbols/config: `#define CREATE_TRACE_POINTS` guarded out under `__CHECKER__`.
- Dependencies/integration: must exist exactly once to provide tracepoint definitions at link time.
- Risks/study notes: intentionally minimal; duplicate instantiation elsewhere would be a build/link issue.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_ttm_buddy_manager.c`
- Purpose: TTM resource-manager backend built on `gpu_buddy` for i915 memory regions, with visible-memory accounting.
- Important symbols/config: private `struct i915_ttm_buddy_manager`, allocator/free hooks `i915_ttm_buddy_man_alloc/free`, placement checks `..._intersects/..._compatible`, debug dump, init/fini/reserve/avail helpers.
- Dependencies/integration: plugs into TTM via `ttm_resource_manager_func`, wraps `gpu_buddy`, and produces `i915_ttm_buddy_resource` allocations used by i915 memory management.
- Risks: visible BAR accounting is separate from buddy allocator availability and must stay balanced across alloc/free/reserve. Placement semantics depend on `lpfn/fpfn`, topdown/contiguous flags, and per-BO page alignment.
- Study notes: this file is the allocator policy layer; actual SG conversion for these resources is in `i915_scatterlist.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_ttm_buddy_manager.h`
- Purpose: public wrapper types and APIs for the buddy-backed TTM manager.
- Important symbols/config: `struct i915_ttm_buddy_resource`, `to_ttm_buddy_resource()`, init/fini/reserve/visible-size/avail APIs, selftest-only visible-size override.
- Dependencies/integration: shared between the TTM manager implementation and users needing to inspect block lists or resource metadata.
- Risks/study notes: `used_visible_size` is tracked in pages, while other size inputs are often bytes; unit discipline matters.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_user_extensions.c`
- Purpose: generic parser/dispatcher for chained userspace extension structs in i915 uAPI.
- Important symbols/config: `i915_user_extensions()`, stack-depth cap `512`, MBZ validation via `check_user_mbz()`, speculative-execution hardening via `array_index_nospec()`.
- Dependencies/integration: used by uAPI ioctl parsing code to walk `struct i915_user_extension` linked lists and dispatch per-extension handlers from a function table.
- Risks: untrusted userspace pointers drive the traversal; the function defends against deep chains, reserved-field misuse, bad indexes, and bad next pointers, but handler-specific validation still lives elsewhere.
- Study notes: this is a reusable pattern for i915 extensible ioctls; “name” is table index, not string.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_user_extensions.h`
- Purpose: declarations for the user-extension dispatch helper.
- Important symbols/config: `i915_user_extension_fn` typedef and `i915_user_extensions()` prototype.
- Dependencies/integration: included by ioctl/uAPI parsing code.
- Risks/study notes: minimal header.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_utils.c`
- Purpose: miscellaneous runtime helpers for CI tainting, VT-d detection, and direct stolen-memory access policy.
- Important symbols/config: `add_taint_for_CI()`, `i915_vtd_active()`, `i915_direct_stolen_access()`.
- Dependencies/integration: uses DRM logging, platform detection macros (`IS_METEORLAKE`), guest detection, uncore register reads, and the stolen-access register/macros from `i915_reg.h`.
- Risks: `i915_direct_stolen_access()` encodes a platform-specific workaround gate; wrong assumptions here could lead to unsafe BAR access on Meteor Lake guests/hosts.
- Study notes: `i915_vtd_active()` treats any guest as effectively VT-d protected, which is a policy choice rather than strict hardware probing.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_utils.h`
- Purpose: shared utility macros and declarations.
- Important symbols/config: `MISSING_CASE`, `i915_probe_error`, `fetch_and_zero`, `check_user_mbz`, `__mask_next_bit`, `is_power_of_2_u64()`, CI taint helpers, `i915_run_as_guest()`, declarations for VT-d/stolen-access helpers.
- Dependencies/integration: broadly included; `check_user_mbz` and `fetch_and_zero` are especially common low-level idioms in this subset.
- Risks/study notes: several macros have side effects and should be used with simple lvalues/expressions only.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_vgpu.c`
- Purpose: Intel GVT-g guest support: detect vGPU environment, expose capabilities, notify display readiness, and balloon unavailable GGTT address space.
- Important symbols/config: `intel_vgpu_detect()`, `intel_vgpu_register()`, capability queries (`intel_vgpu_has_*`), ballooning helpers `intel_vgt_balloon()/deballoon()`, static `bl_info` reservation storage.
- Dependencies/integration: reads paravirtual interface data directly from PCI BAR space before normal uncore setup, then later uses uncore register access and GGTT reservation APIs.
- Risks: ballooning depends on hypervisor-provided ranges being valid relative to `ggtt->mappable_end` and total GGTT size; bad configuration yields reservation errors or address-space corruption. `bl_info` is global static state, so lifecycle assumptions are important.
- Study notes: the long documentation block explains the “address space ballooning” model clearly; this is the main conceptual value of the file.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_vgpu.h`
- Purpose: public declarations for vGPU detection/capability/ballooning helpers.
- Important symbols/config: `intel_vgpu_detect()`, `intel_vgpu_active()`, capability queries, `intel_vgt_balloon()/deballoon()`.
- Dependencies/integration: used by probe and GGTT setup paths.
- Risks/study notes: thin interface header; semantics depend heavily on the implementation and paravirtual interface definitions elsewhere.
