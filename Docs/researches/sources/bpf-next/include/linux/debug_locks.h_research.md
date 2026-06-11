# Research: sources/bpf-next/include/linux/debug_locks.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/debug_locks.h`
- Purpose: global lock-debugging control and reporting interface.
- Important symbols/config: `debug_locks`, `debug_locks_silent`, `__debug_locks_off()`, `debug_locks_off()`, `DEBUG_LOCKS_WARN_ON()`, `SMP_DEBUG_LOCKS_WARN_ON()`, optional lockdep-backed reporting helpers.
- Dependencies/integration: hooks into oops state, WARN infrastructure, instrumentation boundaries, and lockdep when enabled.
- Risks/study notes: `DEBUG_LOCKS_WARN_ON()` has side effects beyond logging: it permanently disables lock debugging via `debug_locks_off()`. Callers should treat it as a one-way circuit breaker, not a cheap assertion.
