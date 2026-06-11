# Research: sources/bpf-next/lib/smp_processor_id.c

Source group: `group-003982-01f7dcbc0e72`
Grouped report: `Docs/researches/groups/group-003982-01f7dcbc0e72_research.md`

## `sources/bpf-next/lib/smp_processor_id.c`
- Purpose: debug implementation for catching illegal `smp_processor_id()`-style CPU-local access in preemptible contexts.
- Important symbols: `check_preemption_disabled()`, `debug_smp_processor_id()`, and `__this_cpu_preempt_check()`.
- Dependencies/config: depends on scheduler state (`preempt_count`, `current->migration_disabled`, `system_state`), IRQ state, percpu-thread detection, and no-instrumentation sections.
- Integration role: diagnostics path used when debug/preemption checks are enabled to warn about unsafe CPU-local assumptions.
- Risks: recursion avoidance is explicit via `preempt_disable_notrace()` and instrumentation guards. Any change here must preserve “warn without causing more tracing/preemption trouble”.
- Study notes: the function is mostly a whitelist of contexts where raw CPU ID use is valid; understanding those exemptions is more important than the printing code.
