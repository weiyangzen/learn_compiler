# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_context_types.h

Source group: `group-001675-41816f7b3cd4`
Grouped report: `Docs/researches/groups/group-001675-41816f7b3cd4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_context_types.h`
- Purpose: defines `struct intel_context` and `struct intel_context_ops`, including scheduling, GuC, runtime stats, pinning, signal lists, and parallel-submission state.
- Important symbols: ops hooks (`alloc`, `pin`, `unpin`, `sched_disable`, `create_virtual`, `create_parallel`), context flags, `signal_lock/signals`, `active`, `sseu`, `guc_state`, `parallel`, `watchdog`, runtime EWMA stats.
- Dependencies: active-tracking types, sw-fence, engine/SSEU/wakeref types, GuC FW interface structures.
- Integration role: foundational type contract for nearly every GT subsystem touching execution contexts.
- Risks: very large state surface with multiple lock domains and some RCU-visible fields; ops semantics are only partially documented by comments and call sites.
- Study notes: understanding this struct pays off across the rest of the files; especially note which fields are list links, which are protected by mutex/spinlock, and which are lifecycle flags.
