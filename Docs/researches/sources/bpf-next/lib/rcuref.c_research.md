# Research: sources/bpf-next/lib/rcuref.c

Source group: `group-003981-4eead9a23caf`
Grouped report: `Docs/researches/groups/group-003981-4eead9a23caf_research.md`

## `sources/bpf-next/lib/rcuref.c`
- Purpose: slowpath logic for `rcuref`, a scalable reference-count scheme for RCU-managed objects.
- Important symbols: `rcuref_get_slowpath()` and `rcuref_put_slowpath()`.
- Dependencies: `rcuref_t`, atomic ops, `RCUREF_*` zone constants (`MAXREF`, `SATURATED`, `RELEASED`, `DEAD`, `NOREF`), `WARN_ONCE`, and `smp_acquire__after_ctrl_dep()`.
- Integration role: complements fast-path inline ops in headers by handling dead-zone, no-ref, and saturation cases safely under races.
- Risks: semantics are subtle: dead/saturated zones intentionally absorb unconditional increments/decrements. Misunderstanding the RCU lifetime contract can still create UAF outside the counter’s guarantees.
- Study notes: successful last put is the `NOREF -> DEAD` cmpxchg; failed cmpxchg means a concurrent get/put won the race and the caller must not destroy the object.
