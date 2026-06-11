# Research: sources/bpf-next/lib/locking-selftest.c

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/locking-selftest.c`
- Purpose: exhaustive lockdep/locking API selftest harness covering deadlocks, recursion, irq-safety inversions, ww_mutex rules, fs reclaim nesting, wait contexts, local locks, and subclass-name behavior.
- Important symbols/configuration: large macro system (`GENERATE_TESTCASE`, permutation generators, `DO_TESTCASE_*` runners), state reset helpers (`init_shared_classes()`, `reset_locks()`), executor `dotest()`, and entrypoint `locking_selftest()`. Major config gates: `CONFIG_PREEMPT_RT`, `CONFIG_RT_MUTEXES`, `CONFIG_DEBUG_LOCK_ALLOC`, `CONFIG_QUEUED_RWLOCKS`, `CONFIG_PROVE_RAW_LOCK_NESTING`.
- Dependencies/integration: directly exercises lockdep internals, raw/spin/rw/mutex/rwsem/rtmutex/local_lock APIs, ww_mutex, irq/softirq/RCU contexts, and printk-based reporting.
- Risks/study notes: this is intentionally invasive diagnostics code. It manipulates `debug_locks`, preempt counts, migration/RCU nesting, and shared static locks, so it is tightly coupled to kernel lockdep behavior and not reusable application logic.
