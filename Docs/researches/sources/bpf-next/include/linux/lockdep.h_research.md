# Research: sources/bpf-next/include/linux/lockdep.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/lockdep.h`
- Purpose: public runtime lock dependency validator interface.
- Important symbols: lockdep init/reset/register APIs, map/class setters, acquire/release/sync operations, assertion macros, IRQ/preemption context assertions, lock-stat helpers, and convenience wrappers for spin/rw/mutex/rwsem acquisition models.
- Dependencies/integration: layers over `lockdep_types.h`, SMP/percpu state, task recursion counters, debug locks, stack tracing, and optional config gates like `CONFIG_LOCKDEP`, `CONFIG_PROVE_LOCKING`, `CONFIG_LOCK_STAT`.
- Risks/study notes: the header is heavily bifurcated into enabled vs stubbed builds; many “assert” helpers become annotations/no-ops without lockdep, so test coverage must include lockdep-enabled configs to catch ordering bugs.
