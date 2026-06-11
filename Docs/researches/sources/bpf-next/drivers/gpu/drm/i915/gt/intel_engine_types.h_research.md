# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_types.h

Source group: `group-001676-20f78ccf60da`
Grouped report: `Docs/researches/groups/group-001676-20f78ccf60da_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_types.h`
- Purpose: central type/constant header for i915 GT engines; it defines engine classes/IDs, execlists state containers, stats structs, TLB invalidation metadata, and the main `struct intel_engine_cs`.
- Important symbols/configuration: engine class macros (`RENDER_CLASS`..`COMPUTE_CLASS`), engine count limits (`I915_MAX_VCS`, `I915_MAX_BCS`, etc.), `enum intel_engine_id`, `intel_engine_mask_t`, `VIRTUAL_ENGINES`, `DECLARE_EWMA(_engine_latency, 6, 4)`, and engine capability flags such as `I915_ENGINE_HAS_PREEMPTION`, `I915_ENGINE_HAS_TIMESLICES`, `I915_ENGINE_IS_VIRTUAL`.
- `struct intel_engine_execlists` is the key submission-state record: timers for timeslice/preempt, `active`/`inflight`/`pending` request arrays, CSB pointers, virtual-engine RB tree, and selftest hooks. `struct intel_engine_cs` then embeds this plus PMU, status page, workarounds, IRQ hooks, reset hooks, submission callbacks, stats, tunables, and OA group mapping.
- Dependencies: Linux core containers/timers/seqcount/rbtree/irq_work, plus i915-local scheduler, PMU, context, timeline, uncore, wakeref, and workaround types.
- Integration role: this is the ABI between engine-management code and backends such as execlists or GuC; most engine code will fill function pointers and flags here, then consume the inline helpers like `intel_engine_has_preemption()`.
- Risks: this struct is concurrency-heavy and stateful; mis-setting flags or callbacks can silently desynchronize reset, power, IRQ, or submission behavior. The union for UABI registration (`uabi_llist`/`uabi_list`/`uabi_node`) is particularly easy to misuse across lifecycle phases.
- Study notes: track `intel_engine_cs` field groups in order: identity/UABI, scheduling/context state, power/legacy state, callbacks, execlists, flags/parser tables, stats/props. The inline flag helpers are the intended read path for most features.
