## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen8_engine_cs.c`
- Purpose: emits low-level GPU command streamer sequences for request setup/teardown on Gen8/11/12, including cache/TLB flushes, batch-buffer start, breadcrumbs, and preemption-related tails.
- Important symbols: `gen8/gen11/gen12_emit_flush_{rcs,xcs}()`, `gen8_emit_init_breadcrumb()`, `gen{8,11,12}_emit_fini_breadcrumb_*()`, `gen8/xehp_emit_bb_start*()`, `gen12_emit_aux_table_inv()`, `preparser_disable()`, `mtl_dummy_pipe_control()`.
- Dependencies: request/ring APIs (`intel_ring_begin/advance`, `intel_ring_offset`), MMIO/register helpers, engine/request structures, timeline/HWSP layout, and many platform feature macros (`GRAPHICS_VER*`, `HAS_3D_PIPELINE`, `IS_DG2`, `intel_uc_uses_guc_submission`).
- Integration role: this is the command-emission layer beneath request submission; other scheduler/context code depends on these exact MI/PIPE_CONTROL packets to make request ordering, visibility, completion signaling, and preemption safe.
- Risks: emitted DW counts must exactly match reserved ring space; multiple platform-specific WAs are encoded inline; gen12 parser behavior is explicitly called out as unsafe for same-context self-modifying code unless parser disabling or a separate context is used.
- Study notes: read alongside `gen8_engine_cs.h` for packet formats and alongside request lifecycle code to see where init-breadcrumb, BB start, and fini-breadcrumb hooks are installed.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen8_engine_cs.h`
- Purpose: declares the engine-CS emission entry points and provides inline packet builders for PIPE_CONTROL, GGTT writes, and `MI_FLUSH_DW`.
- Important symbols: `__gen8_emit_pipe_control()`, `gen8_emit_pipe_control()`, `gen12_emit_pipe_control()`, `gen8/gen12_emit_ggtt_write_rcs()`, `gen8_emit_ggtt_write()`, `__gen8_emit_flush_dw()`.
- Dependencies: command bit definitions from `intel_gpu_commands.h`, register constants from `intel_gt_regs.h`, and alignment/assertion helpers like `GEM_BUG_ON()` and `IS_ALIGNED()`.
- Integration role: central ABI-like helper surface for all command emission in `gen8_engine_cs.c`; any caller relies on these helpers to lay out exact six-DW PIPE_CONTROL and four-DW flush packets.
- Risks: alignment requirements are strict (`gtt_offset` qword alignment, MI_FLUSH_DW bit-5 restriction); helper semantics differ slightly between gen8/gen12 via split flag groups.
- Study notes: this header is the shortest path to understanding the raw packet encodings used by the request emission code.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen8_ppgtt.c`
- Purpose: implements Gen8+ per-process GTT creation, scratch setup, page-table allocation/free, range clear/insert, huge-page handling, and virtualization notifications.
- Important symbols: `gen8_ppgtt_create()`, `gen8/gen12_pte_encode()`, `gen8_ppgtt_alloc()/clear()/foreach()`, `gen8_ppgtt_insert()`, `gen8_ppgtt_insert_entry()`, `xehp_ppgtt_insert_huge()`, `gen8_init_scratch()`, `gen8_init_rsvd()`.
- Dependencies: GEM object/page-table allocators, scatterlist iteration, VM/page-directory abstractions, cache/PAT policy helpers, LMEM support, vGPU notification/MMIO writes, and GT feature macros such as `HAS_64K_PAGES`, `HAS_LMEM`, `i915_vm_is_4lvl`.
- Integration role: this is the VM backend plugged into `i915_address_space`; higher-level bind/unbind code uses its callbacks for VA range allocation, population, and teardown.
- Risks: heavy dependence on atomic `used` counts and lock ordering; huge-page paths mutate PDE/PTE layout (`is_compact`, 64K/2M markers) and must stay consistent with hardware interpretation; scratch/rsvd handling changes visible VM size.
- Study notes: follow the flow `gen8_ppgtt_create()` -> VM callback assignments -> insert/clear helpers; the file also shows the generational transition from legacy cache-level encodings to explicit Gen12 PAT bits.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen8_ppgtt.h`
- Purpose: public entry points for Gen8 PPGTT creation and GGTT PTE encoding.
- Important symbols: `gen8_ppgtt_create()`, `gen8_ggtt_pte_encode()`.
- Dependencies: only forward declarations plus kernel basic types.
- Integration role: lightweight interface used by GT/MM code to instantiate this VM implementation without exposing internal page-table helpers.
- Risks: the header exposes little policy; real behavior lives entirely in the `.c` file.
- Study notes: treat this as the module boundary for the Gen8+ PPGTT backend.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen8_renderstate.c`
- Purpose: embeds a generated Gen8 “null render state” batch and relocation table.
- Important symbols: `gen8_null_state_relocs[]`, `gen8_null_state_batch[]`, `RO_RENDERSTATE(8)`.
- Dependencies: `intel_renderstate.h` and the `RO_RENDERSTATE` macro, which likely exposes this data to the rest of the driver.
- Integration role: binary tooling/state blob for initializing render engine state without constructing commands programmatically.
- Risks: opaque generated command data is hard to audit manually; relocation offsets must stay matched to the batch image.
- Study notes: useful mainly as data, not logic; compare with `gen9_renderstate.c` to see generation-to-generation state blob drift.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen9_renderstate.c`
- Purpose: embeds the generated Gen9 null render-state batch and relocation table.
- Important symbols: `gen9_null_state_relocs[]`, `gen9_null_state_batch[]`, `RO_RENDERSTATE(9)`.
- Dependencies: same pattern as Gen8 via `intel_renderstate.h`.
- Integration role: provides a prebuilt render-state program/image for Gen9 hardware.
- Risks: same as Gen8 renderstate: generated binary payload, relocation offsets are critical, and semantic review from source alone is limited.
- Study notes: compare with Gen8 to identify format or command-sequence changes carried by hardware generation.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/hsw_clear_kernel.c`
- Purpose: contains a generated Haswell kernel program blob, likely used by a GPU clear path.
- Important symbols: single `hsw_clear_kernel[]` instruction array.
- Dependencies: none shown in this excerpt; this file is pure binary data.
- Integration role: binary payload consumed elsewhere as a GPU kernel rather than C logic.
- Risks: completely opaque without the consumer or ISA disassembly; any size/format mismatch would only show up at runtime.
- Study notes: treat as firmware-like embedded code; the source value here is knowing that the driver ships a precompiled HSW kernel blob.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_breadcrumbs.c`
- Purpose: manages request completion signaling via engine interrupts, deferred `irq_work`, per-context waiter lists, and DMA-fence completion callbacks.
- Important symbols: `intel_breadcrumbs_create()`, `i915_request_enable_breadcrumb()`, `i915_request_cancel_breadcrumb()`, `signal_irq_work()`, `insert_breadcrumb()`, `intel_context_remove_breadcrumbs()`, `intel_engine_print_breadcrumbs()`.
- Dependencies: engine IRQ enable/disable hooks, GT PM wakerefs, RCU-protected context/request lists, DMA-fence internals, request state helpers, and timeline retirement hooks.
- Integration role: this is the bridge between GPU completion interrupts and fence signaling seen by request waiters; it also controls when per-engine breadcrumb IRQs stay armed.
- Risks: concurrency-heavy code with mixed spinlocks, RCU, `irq_work`, and atomic flags; ordering of per-context `signals` list is correctness-critical; lazy IRQ arm/disarm logic optimizes latency/power but complicates reasoning.
- Study notes: read `signal_irq_work()` carefully; it explains the design tradeoff between interrupt cost and waiter wakeup latency.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_breadcrumbs.h`
- Purpose: public API for breadcrumb lifecycle, parking/unparking, request attachment/cancellation, and debug printing.
- Important symbols: `intel_breadcrumbs_{create,free,reset}`, `intel_breadcrumbs_{park,unpark}`, `intel_engine_signal_breadcrumbs()`, `i915_request_enable_breadcrumb()`, `intel_context_remove_breadcrumbs()`, `intel_breadcrumbs_get/put()`.
- Dependencies: `intel_breadcrumbs_types.h`, `irq_work`, kref, and engine/request/context forward declarations.
- Integration role: callers in engine PM, request, and interrupt paths use this header to manage completion signaling infrastructure.
- Risks: inline park/unpark mutates `active`; misuse can leave IRQs armed or parked incorrectly.
- Study notes: pair with `intel_breadcrumbs_types.h` for structure layout and with the `.c` file for synchronization semantics.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_breadcrumbs_types.h`
- Purpose: defines `struct intel_breadcrumbs`, the state container for breadcrumb signaling and IRQ management.
- Important symbols: `ref`, `active`, `signalers`, `signaled_requests`, `irq_work`, `irq_enabled`, `irq_armed`, `irq_engine`, `irq_enable/disable`.
- Dependencies: engine types, wakeref type, kref/list/spinlock primitives.
- Integration role: shared data model used by breadcrumbs code, engine PM, and debug dumping.
- Risks: several fields are coupled to strict locking domains (`signalers_lock`, `irq_lock`) and to RCU visibility.
- Study notes: the block comment captures the intended “delegate bottom-half to first client” model and is useful context before reading implementation.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_context.c`
- Purpose: implements intel-context allocation, pin/unpin, active tracking, lifetime management, request creation, parent/child binding, runtime accounting, banning, and revocation.
- Important symbols: `intel_context_create()`, `intel_context_alloc_state()`, `__intel_context_do_pin/_ww()`, `__intel_context_do_unpin()`, `intel_context_create_request()`, `intel_context_prepare_remote_request()`, `intel_context_get_active_request()`, `intel_context_ban()`, `intel_context_revoke()`.
- Dependencies: GEM WW locking and pinning, engine/timeline/ring objects, `i915_active`, GuC state, PM wakerefs, request creation, tracepoints, and DRM client accounting.
- Integration role: core hardware-context management layer; schedulers, request creation, SSEU reconfiguration, breadcrumbs, and PM all depend on its pinning and lifecycle guarantees.
- Risks: pin/unpin path is subtle and spans object locks, active references, PM state, and async `sched_disable`; parallel/parent-child relations add extra lifetime constraints; request creation does lockdep surgery around timeline mutex nesting.
- Study notes: the critical path is `intel_context_pin()` -> `__intel_context_do_pin_ww()` -> engine ops hooks; that is the backbone of making a context executable.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_context.h`
- Purpose: exports the intel-context API plus many inline helpers for state flags, pinning, timeline locking, power transitions, and scheduling properties.
- Important symbols: `intel_context_pin/unpin`, `intel_context_lock_pinned()`, `intel_context_enter/exit`, `intel_context_timeline_lock()`, `intel_context_is_*` flag helpers, `intel_context_ban()/revoke()`, `intel_context_clock()`.
- Dependencies: context/engine/timeline/ring/request types, PM helpers, trace macros, and bitops/lockdep.
- Integration role: main call surface used across GT code to manipulate context state without touching struct internals directly.
- Risks: many semantics are encoded as inline flag checks/setters; misuse of child/parent helpers or timeline-lock nesting can break invariants silently.
- Study notes: this header is the best map of context state machine bits and the intended public contract around pinning and scheduling.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_context_param.h`
- Purpose: trivial parameter helper for per-context watchdog timeout configuration.
- Important symbols: `intel_context_set_watchdog_us()`.
- Dependencies: `intel_context.h`.
- Integration role: isolates a tiny configurable field write behind an API.
- Risks: no validation is done here; callers must ensure timeout policy is sensible.
- Study notes: shows that watchdog configuration is just stored on the context, not acted on here.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_context_sseu.c`
- Purpose: updates per-context RPCS/SSEU configuration, either lazily for idle contexts or by submitting an ordered kernel request to patch a live context image.
- Important symbols: `intel_context_reconfigure_sseu()`, `gen8_modify_rpcs()`, `gen8_emit_rpcs_config()`.
- Dependencies: context pinning, kernel request creation, remote-request serialization, GGTT offsets into LRC state, MI store command emission, and `intel_sseu_make_rpcs()`.
- Integration role: control path for per-context EU/slice partitioning, implemented by writing the context image field `CTX_R_PWR_CLK_STATE`.
- Risks: only valid on Gen8+; live-context modification depends on remote ordered request submission and correct state offset calculation.
- Study notes: this is a compact example of “modify another context via a kernel request” rather than direct CPU writes.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_context_types.h`
- Purpose: defines `struct intel_context` and `struct intel_context_ops`, including scheduling, GuC, runtime stats, pinning, signal lists, and parallel-submission state.
- Important symbols: ops hooks (`alloc`, `pin`, `unpin`, `sched_disable`, `create_virtual`, `create_parallel`), context flags, `signal_lock/signals`, `active`, `sseu`, `guc_state`, `parallel`, `watchdog`, runtime EWMA stats.
- Dependencies: active-tracking types, sw-fence, engine/SSEU/wakeref types, GuC FW interface structures.
- Integration role: foundational type contract for nearly every GT subsystem touching execution contexts.
- Risks: very large state surface with multiple lock domains and some RCU-visible fields; ops semantics are only partially documented by comments and call sites.
- Study notes: understanding this struct pays off across the rest of the files; especially note which fields are list links, which are protected by mutex/spinlock, and which are lifecycle flags.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine.h`
- Purpose: engine-wide public interface and macros for MMIO access, engine masks, status-page access, engine capability checks, dumps, virtual/parallel engine support, and request submission helpers.
- Important symbols: `ENGINE_READ/WRITE*` macros, engine-mask helpers (`RCS_MASK`, `CCS_MASK`, etc.), HWSP constants (`I915_GEM_HWS_*`), `intel_engine_*` function declarations, `intel_engine_create_virtual()`, `intel_engine_has_heartbeat()`.
- Dependencies: uncore/MMIO helpers, engine/GT/request/timeline types, PMU/selftest/workaround infrastructure.
- Integration role: primary umbrella header for the engine subsystem; many other files depend on its macros, register access wrappers, and function contracts.
- Risks: macro-heavy API can hide ordering/side effects; some helpers encode hardware assumptions like engine-class masks and status-page layout.
- Study notes: use this as the glossary for engine concepts before diving into `intel_engine_cs.c` and PM/heartbeat code.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_cs.c`
- Purpose: initializes engine objects, determines engine masks and MMIO bases, sets defaults/capabilities, manages status pages, breadcrumbs, sched engines, pinned kernel contexts, TLB invalidation info, idle/stop logic, register dumps, and common engine lifecycle.
- Important symbols: `intel_engines_init_mmio()`, `intel_engines_init()`, `intel_engine_setup()`, `intel_engine_context_size()`, `engine_setup_common()`, `engine_init_common()`, `init_status_page()`, `intel_engine_init_tlb_invalidation()`, `intel_engine_stop_cs()`, `intel_engine_is_idle()`, `intel_engine_dump()`.
- Dependencies: almost every GT subsystem: uncore/MMIO, request/scheduler, breadcrumbs, contexts, execlists or GuC submission, GT PM, workarounds, media/compute fuse handling, status-page GEM/VMA setup.
- Integration role: central assembly point for physical engine objects and their common runtime behavior, independent of the chosen submission backend.
- Risks: broad platform matrix with many per-generation tables and fuse rules; incorrect engine-mask or MMIO-base decisions would corrupt the whole engine topology; stop/reset/idle logic must operate safely during failure recovery.
- Study notes: start from `intel_engines_init_mmio()` and `intel_engines_init()`; they show the separation between discovering engines, creating engine objects, and attaching backend-specific submission.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_heartbeat.c`
- Purpose: implements periodic heartbeat requests used to detect hangs, flush barrier work, and escalate request priority before resetting an engine.
- Important symbols: `intel_engine_init_heartbeat()`, `intel_engine_set_heartbeat()`, `intel_engine_pulse()`, `intel_engine_flush_barriers()`, internal `heartbeat()` worker, `next_heartbeat()`, `reset_engine()`.
- Dependencies: engine PM, kernel context request creation, scheduler priorities, hangcheck parameter, request submit/completion state, reset handling, delayed work.
- Integration role: liveness watchdog for active engines; ties scheduler behavior, preemption capability, and error handling together.
- Risks: heuristic behavior depends on heartbeat interval and preempt timeout; the code explicitly notes non-default heartbeat values can weaken reset precision; relies on kernel-context submission succeeding while the engine is active.
- Study notes: the escalation path is important: normal heartbeat -> reprioritize -> barrier priority -> reset if still stuck.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_heartbeat.h`
- Purpose: public declarations for heartbeat init/control and GT-wide park/unpark helpers.
- Important symbols: `intel_engine_init_heartbeat()`, `intel_engine_set_heartbeat()`, `intel_engine_{park,unpark}_heartbeat()`, `intel_gt_{park,unpark}_heartbeats()`, `intel_engine_pulse()`, `intel_engine_flush_barriers()`.
- Dependencies: forward declarations only.
- Integration role: minimal API boundary for PM and debug/control paths.
- Risks: policy is entirely in the `.c`; this header only exposes entry points.
- Study notes: compact surface; useful for locating where heartbeat functionality is invoked.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_pm.c`
- Purpose: handles per-engine wakeref transitions, park/unpark sequences, kernel-context switch on idle, heartbeat/breadcrumb parking, pinned-context resets, and GSC idle-message enablement.
- Important symbols: `intel_engine_init__pm()`, `__engine_unpark()`, `__engine_park()`, `switch_to_kernel_context()`, `intel_engine_reset_pinned_contexts()`, `wf_ops`.
- Dependencies: wakeref framework, heartbeat, breadcrumbs, context reset hooks, request creation/queueing, GT PM, idle barriers, GSC power registers.
- Integration role: synchronizes engine runtime power management with execution state so that the engine parks only from a known-safe context and unpark resets stale kernel context state.
- Risks: park path relies on subtle serialization between PM, request retirement, and timeline active counts; failure to switch to kernel context leaves the engine busy and defers parking.
- Study notes: this file is the reason kernel contexts are permanently pinned and special-cased throughout the engine subsystem.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_pm.h`
- Purpose: inline API for engine wakeref operations and safe kernel-request creation.
- Important symbols: `intel_engine_pm_{is_awake,get,put,get_if_awake,put_async,put_delay,flush}`, `intel_engine_pm_might_get/put()`, `intel_engine_create_kernel_request()`.
- Dependencies: engine/request/GT PM types and `intel_wakeref`.
- Integration role: convenience layer used broadly by request, heartbeat, context, and breadcrumb code to serialize with engine runtime PM.
- Risks: the special comment on `intel_engine_create_kernel_request()` matters: kernel-context use outside the PM barrier must wrap its own engine wakeref.
- Study notes: small header, but the inline helpers encode the expected PM discipline for engine-facing code.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_regs.h`
- Purpose: register-definition header for engine/ring MMIO blocks and many bitfields across generations.
- Important symbols: ring registers (`RING_HEAD/TAIL/CTL/MI_MODE/...`), execution list registers, PDP/context-control registers, predicate registers, force-to-nonpriv slots, power/clock state bits, and many per-register field masks.
- Dependencies: only `i915_reg_defs.h`.
- Integration role: shared ABI-like source of truth for MMIO offsets and bit encodings used throughout engine command, init, dump, reset, and PM code.
- Risks: hardware-facing constants are brittle; incorrect field use can cause subtle engine breakage. Some names overlap by generation or engine class, so call-site context matters.
- Study notes: indispensable reference when tracing `ENGINE_READ/WRITE()` usage in engine and command-emission files.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_stats.h`
- Purpose: inline helpers for execlists engine-busyness accounting.
- Important symbols: `intel_engine_context_in()`, `intel_engine_context_out()`.
- Dependencies: engine stats layout from `intel_engine.h`, seqcount, IRQ-save sections, `ktime_get()`.
- Integration role: updates per-engine active nesting and cumulative runtime totals used for PMU/stats reporting.
- Risks: assumes writer serialization outside these helpers; misuse of nesting (`active`) would skew accounting or trip `GEM_BUG_ON`.
- Study notes: short but important for understanding how engine-level runtime differs from per-context runtime tracked elsewhere.
