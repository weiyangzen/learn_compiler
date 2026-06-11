## `sources/bpf-next/drivers/gpu/drm/i915/gvt/scheduler.c`
- Purpose: core GVT workload scheduler for vGPU submissions. It builds shadow contexts/ring buffers, dispatches guest work as `i915_request`s, tracks schedule-in/out events, and copies completion state back into guest memory.
- Important symbols: `populate_shadow_context()`, `intel_gvt_scan_and_shadow_workload()`, `prepare_workload()`, `dispatch_workload()`, `complete_current_workload()`, `workload_thread()`, `intel_vgpu_create_workload()`, `intel_vgpu_queue_workload()`. State pivots on `struct intel_vgpu_workload`, `scheduler->current_workload[]`, `submission.shadow[]`, `shadow_mm`, `shadow_bb`, and `wa_ctx`.
- Dependencies/integration: tightly coupled to i915 request/context machinery (`intel_context`, `i915_request`, ring helpers), GVT guest GPA/GMA translation, MM shadowing, MMIO context switching, and scheduler policy hooks. Uses notifier callbacks on engine context status to switch MMIO ownership between host and vGPU.
- Risks: heavy lock/wait choreography (`vgpu_lock`, `sched_lock`, `mmio_context_lock`, waitqueues, atomics) makes race handling central. Directly mutates page-directory scatterlist DMA addresses via `set_dma_address()`; file itself notes this is questionable. Error paths are numerous and partly asymmetrical. Guest context copying depends on hardware/gen quirks (eg. Broadwell page count special case, OA register preservation).
- Study notes: read as a pipeline: workload creation -> scan/shadow -> request alloc -> context/ring/WA prep -> submit -> notifier-driven schedule state -> guest context writeback -> cleanup. The duplicated `RING_CTX_OFF` macro later in file is notable but harmless preprocessor reuse.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/scheduler.h`
- Purpose: public scheduler/workload definitions for GVT submission.
- Important symbols: `struct intel_gvt_workload_scheduler`, `struct intel_shadow_wa_ctx`, `struct intel_vgpu_workload`, `struct intel_vgpu_shadow_bb`, `workload_q_head()`, plus lifecycle APIs such as `intel_vgpu_create_workload()`, `intel_vgpu_destroy_workload()`, `intel_vgpu_setup_submission()`, `intel_vgpu_select_submission_ops()`.
- Dependencies/integration: pulls in engine types plus GVT execlist/interrupt headers; this is the type contract consumed by `scheduler.c` and submission-policy code.
- Risks: `intel_vgpu_workload` aggregates many ownership domains at once (request, shadow mm, batch buffers, pending events, waitqueues, WA context), so cleanup ordering is critical.
- Study notes: this header is the quickest map of scheduler state; read it before `scheduler.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/trace.h`
- Purpose: defines GVT tracepoints for page-table shadowing, GMA translation, command parsing, interrupt propagation, MMIO switching, and MSI injection.
- Important symbols: `TRACE_EVENT()` blocks for `spt_alloc`, `spt_free`, `gma_translate`, `gvt_command`, `write_ir`, `render_mmio`, etc.; `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE` for trace generation.
- Dependencies/integration: kernel tracepoint framework, string formatting, and GVT runtime callsites elsewhere in the subsystem.
- Risks: several events stringify into fixed-size buffers (`MAX_BUF_LEN`, `GVT_CMD_STR_LEN`, `GVT_TEMP_STR_LEN`), so output truncation is possible. Trace payloads include raw command arrays, which can be verbose/costly.
- Study notes: useful for understanding what subsystem authors considered observable/debug-worthy.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/trace_points.c`
- Purpose: tracepoint instantiation unit.
- Important symbols: `CREATE_TRACE_POINTS` and inclusion of `"trace.h"` under `#ifndef __CHECKER__`.
- Dependencies/integration: required one-per-trace-header compilation unit for the macros in `trace.h` to emit definitions.
- Risks: minimal; correctness depends on matching include path/header conventions.
- Study notes: no behavior here beyond tracepoint materialization.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/vgpu.c`
- Purpose: vGPU lifecycle management: type enumeration, activation/deactivation, creation/destruction, resource setup, submission setup, and reset flows.
- Important symbols: `populate_pvinfo_page()`, `intel_gvt_init_vgpu_types()`, `intel_gvt_create_vgpu()`, `intel_gvt_destroy_vgpu()`, `intel_gvt_reset_vgpu_locked()`, plus static `intel_vgpu_configs[]` describing supported vGPU profiles.
- Dependencies/integration: ties together MMIO, GTT, display, opregion, scheduler policy, debugfs, submission, and resource allocation. Uses `idr` for vGPU IDs and populates para-virtual info (`vgt_if`) registers.
- Risks: reset path is broad and stateful; correctness depends on exact ordering of scheduling stop, idle wait, submission reset, PPGTT invalidation, MMIO/display/resource reset. Type creation depends on aperture/hidden GM calculations and fixed config table assumptions.
- Study notes: creation path is staged with structured unwind labels; reset path distinguishes DMLR vs GT reset and is important for reuse/security semantics.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_active.c`
- Purpose: generic GPU activity tracker spanning multiple timelines/fences. Tracks latest active fence(s), supports acquire/release lifecycle, waits, barriers, and lazy retirement.
- Important symbols: `struct active_node`, `__i915_active_init()`, `i915_active_add_request()`, `i915_active_acquire()`, `i915_active_release()`, `__i915_active_wait()`, `i915_request_await_active()`, barrier helpers, and `__i915_active_fence_set()`.
- Dependencies/integration: deep dependence on dma-fence semantics, i915 requests/timelines, rbtrees, workqueues, debugobjects, engine barrier tasks, and PM refs.
- Risks: concurrency-heavy code with RCU, fence locking, cmpxchg, per-active rbtrees, deferred retirement, and special “barrier” sentinel encoding via `ERR_PTR`. Bugs here would manifest as hangs, missed wakeups, dependency loops, or use-after-free.
- Study notes: conceptually split into three layers: per-timeline node lookup/cache, global active refcount/lifecycle, and barrier preallocation/attachment for kernel-context ordering.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_active.h`
- Purpose: public API for `i915_active` and `i915_active_fence`.
- Important symbols: `__i915_active_fence_init()`, `i915_active_fence_set()`, `i915_active_fence_get()`, `i915_active_add_request()`, `i915_active_wait()`, `i915_active_acquire_preallocate_barrier()`, `i915_request_add_active_barriers()`, `i915_active_create()/get()/put()`, and await flag bits.
- Dependencies/integration: includes active type definitions and request API; used by resource-tracking code across GEM/GT subsystems.
- Risks: APIs expose lifetime-sensitive operations; callers must balance acquire/release and understand exclusive vs per-timeline tracking.
- Study notes: comments provide a strong conceptual model for why one fence per timeline is enough.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_active_types.h`
- Purpose: data-structure definitions backing `i915_active`.
- Important symbols: `struct i915_active_fence` and `struct i915_active` fields: `count`, `mutex`, `tree_lock`, `cache`, `tree`, `excl`, `flags`, `active/retire` callbacks, `work`, `preallocated_barriers`.
- Dependencies/integration: minimal type-only header shared by public API and implementation.
- Risks: the exposed layout is tightly coupled to implementation tricks like cached node reuse and barrier preallocation.
- Study notes: this is the smallest place to see the tracker’s state model.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_bo.c`
- Purpose: adapter layer implementing `intel_display_bo_interface` for i915 GEM objects used by display code.
- Important symbols: small property predicates (`i915_bo_is_tiled()`, etc.), `i915_bo_framebuffer_init()`, `i915_bo_framebuffer_lookup()`, and exported `i915_display_bo_interface`.
- Dependencies/integration: bridges display-parent interface to GEM/object helpers, framebuffer mmap/read paths, debugfs description, and PXP key checks.
- Risks: framebuffer validation is generation- and tiling-sensitive; mismatched modifier/tiling/stride rules return hard errors. LMEM-only requirement for some discrete cases is enforced here.
- Study notes: mostly thin wrappers, but `framebuffer_init()` contains the real policy.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_bo.h`
- Purpose: exports the display BO interface instance.
- Important symbols: `extern const struct intel_display_bo_interface i915_display_bo_interface;`
- Dependencies/integration: consumed by display code that wants i915-specific object operations.
- Risks: none beyond interface/version coupling.
- Study notes: header is intentionally tiny.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_cmd_parser.c`
- Purpose: software batch-buffer command parser/validator for privileged or security-sensitive engines/platforms.
- Important symbols: command descriptor/table types, large static command and register whitelist tables, `intel_engine_init_cmd_parser()`, `intel_engine_cleanup_cmd_parser()`, `intel_engine_cmd_parser()`, `check_cmd()`, `check_bbstart()`, `copy_batch()`, and `i915_cmd_parser_get_version()`.
- Dependencies/integration: tied to engine class/generation, GPU command encodings, MMIO register definitions, GEM object mapping/caching rules, VMA offsets, and engine flags (`I915_ENGINE_REQUIRES_CMD_PARSER`, `I915_ENGINE_USING_CMD_PARSER`).
- Risks: security-critical. Correctness depends on sorted tables, accurate length decoding, proper whitelist coverage, and correct trampoline fallback semantics. Misclassification can either over-restrict userspace or allow unsafe command/register/memory access.
- Study notes: file is table-driven first, parser second. Read initialization logic to know which engines/platforms actually use which tables.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_cmd_parser.h`
- Purpose: public declarations for command parser setup, cleanup, execution, and version reporting.
- Important symbols: `intel_engine_init_cmd_parser()`, `intel_engine_cleanup_cmd_parser()`, `intel_engine_cmd_parser()`, `i915_cmd_parser_get_version()`, `I915_CMD_PARSER_TRAMPOLINE_SIZE`.
- Dependencies/integration: used by engine bring-up and command submission paths.
- Risks: callers need to size trampoline space correctly and honor parser enablement requirements.
- Study notes: this header exposes the parser as an engine service, not a standalone module.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_config.c`
- Purpose: config-derived fence timeout helper.
- Important symbols: `i915_fence_context_timeout()`.
- Dependencies/integration: uses `CONFIG_DRM_I915_FENCE_TIMEOUT` and `msecs_to_jiffies_timeout()`.
- Risks: timeout is disabled for `context == 0`; callers must understand `0` means “no timeout”.
- Study notes: tiny file, but it centralizes one policy decision.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_config.h`
- Purpose: declaration plus convenience wrapper for fence timeout lookup.
- Important symbols: `i915_fence_context_timeout()`, `i915_fence_timeout()`.
- Dependencies/integration: general config helper header.
- Risks: none visible.
- Study notes: `i915_fence_timeout()` simply uses `U64_MAX` as a nonzero context token.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_debugfs.c`
- Purpose: registers major i915 debugfs nodes and implements several info/control handlers.
- Important symbols: `i915_debugfs_register()`, `i915_debugfs_describe_obj()`, info callbacks (`i915_capabilities`, `i915_engine_info`, `i915_runtime_pm_status`, etc.), writable controls like `i915_wedged`, `i915_perf_noa_delay`, and `i915_gem_drop_caches`.
- Dependencies/integration: debugfs, DRM seq/printer helpers, GT/PM/reset/RPS/GEM/display state, and object/VMA internals. `i915_bo.c` reuses `i915_debugfs_describe_obj()`.
- Risks: debugfs write handlers can force resets, drop caches, or pin forcewake; they are debugging interfaces with real side effects. Object description walks VMA lists with lock dropping/reacquiring.
- Study notes: good map of operational observability; `DROP_*` flags show the intended cache/retire/debug controls.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_debugfs.h`
- Purpose: debugfs API declarations with `CONFIG_DEBUG_FS` stubs.
- Important symbols: `i915_debugfs_register()`, `i915_debugfs_describe_obj()`.
- Dependencies/integration: lets other code call debugfs helpers without ifdefs.
- Risks: none; stubbed-out behavior is explicit.
- Study notes: `i915_debugfs_describe_obj()` is exposed because object-formatting is reused elsewhere.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_debugfs_params.c`
- Purpose: exposes module/runtime parameters under debugfs and provides generic typed read/write handlers.
- Important symbols: `i915_debugfs_params()`, typed fops for `int`, `unsigned int`, `char *`, `_i915_param_create_file` macro, `notify_guc()`, and `GET_I915` container macro.
- Dependencies/integration: `i915_params` definition/macro expansion, debugfs, GuC policy update path, and file-name-based special handling for the `"reset"` parameter.
- Risks: writes mutate live driver params; `char *` writes replace strings dynamically; `"reset"` has side effects into GuC global policy and may roll back on failure. `debugfs_create_file_unsafe()` is used for typed nodes.
- Study notes: parameter directory generation is macro-driven from `I915_PARAMS_FOR_EACH`.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_debugfs_params.h`
- Purpose: declaration for debugfs parameter subtree creation.
- Important symbols: `i915_debugfs_params()`.
- Dependencies/integration: used by `i915_debugfs_register()`.
- Risks: none visible.
- Study notes: minimal glue header.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_deps.c`
- Purpose: dynamic fence dependency collector for migration/unbind-like flows.
- Important symbols: `i915_deps_init()`, `i915_deps_fini()`, `i915_deps_add_dependency()`, `i915_deps_add_resv()`, `i915_deps_sync()`, and internal `i915_deps_grow()`.
- Dependencies/integration: dma-fence, dma-resv iteration, TTM operation context, and realloc-style array management.
- Risks: allocation failure falls back to synchronous waits, changing behavior under memory pressure. Duplicate-context coalescing relies on `dma_fence_is_later()`. Error paths finalize the whole collection.
- Study notes: starts with in-struct single-fence storage and grows only when needed.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_deps.h`
- Purpose: public type/API for dependency collection.
- Important symbols: `struct i915_deps` fields (`single`, `fences`, `num_deps`, `fences_size`, `gfp`) and add/sync/init/fini declarations.
- Dependencies/integration: shared with migration or reservation-walking callers.
- Risks: caller must always `fini()` after successful `init()`.
- Study notes: design favors small collections efficiently.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_display_pc8.c`
- Purpose: implements display-parent PC8 block/unblock hooks using forcewake.
- Important symbols: `i915_display_pc8_block()`, `i915_display_pc8_unblock()`, `i915_display_pc8_interface`.
- Dependencies/integration: display parent interface and uncore forcewake API.
- Risks: forcewake-based PC8 prevention is blunt; mismatched block/unblock calls would affect power behavior.
- Study notes: intentionally tiny policy shim.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_display_pc8.h`
- Purpose: exports the PC8 interface instance.
- Important symbols: `extern const struct intel_display_pc8_interface i915_display_pc8_interface;`
- Dependencies/integration: consumed by display code.
- Risks: none visible.
- Study notes: header-only declaration.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_dpt.c`
- Purpose: implements i915’s display page-table (DPT) object and address-space hooks.
- Important symbols: `struct intel_dpt`, `i915_dpt_to_vm()`, `i915_dpt_pin_to_ggtt()`, `i915_dpt_unpin_from_ggtt()`, `i915_dpt_offset()`, `i915_dpt_create()`, and exported `i915_display_dpt_interface`.
- Dependencies/integration: i915 address-space/vma framework, GGTT pin/iomap, LMEM/stolen/shmem object allocation, display runtime PM bookkeeping, and gen8 PTE encoding.
- Risks: `dpt_clear_range()` is empty, so unbind relies on a no-op clear path here. Pinning/iomap/wakeref flow is delicate. Object allocation falls back across multiple memory types with different properties.
- Study notes: the DPT is modeled as a special `i915_address_space` with `is_dpt=true`, custom bind ops, and a GEM object containing raw PTEs.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_dpt.h`
- Purpose: public DPT helpers and interface export.
- Important symbols: `i915_dpt_to_vm()`, `i915_dpt_pin_to_ggtt()`, `i915_dpt_unpin_from_ggtt()`, `i915_dpt_offset()`, `i915_display_dpt_interface`.
- Dependencies/integration: used by display-side code managing DPT lifecycle and mapping.
- Risks: callers own pin/unpin pairing.
- Study notes: pairs directly with the implementation file and exposes only the minimal control surface.
