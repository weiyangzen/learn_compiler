# Research: sources/bpf-next/include/linux/kcsan.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/kcsan.h`
- Purpose: top-level KCSAN runtime state definition and initialization entrypoint.
- Important symbols: `struct kcsan_ctx` and its fields (`disable_count`, `atomic_next`, nesting state, access mask, scoped access lists), `kcsan_init()`.
- Dependencies: `kcsan-checks.h`, list types, `CONFIG_KCSAN`.
- Integration role: per-thread/per-context bookkeeping consumed by the runtime implementing the checks declared in `kcsan-checks.h`.
- Risks: nested vs flat atomic tracking is intentionally separate; code that annotates synchronization primitives must choose the right model.
- Study notes: weak-memory modeling gets one dedicated `reorder_access`, suggesting the runtime optimizes for low overhead rather than full history.
