# Research: sources/bpf-next/arch/powerpc/lib/qspinlock.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/lib/qspinlock.c`
PowerPC qspinlock slowpath with an MCS-style per-CPU queue plus paravirtual heuristics for stealing, yielding, and “sleepy” contention tracking. Key symbols are `struct qnode/qnodes`, `queued_spin_lock_slowpath()`, `try_to_steal_lock()`, `queued_spin_lock_mcs_queue()`, and the inline asm helpers that manipulate lock word bits (`_Q_LOCKED_VAL`, `_Q_MUST_Q_VAL`, `_Q_SLEEPY_VAL`, tail encoding). Dependencies are arch qspinlock/paravirt interfaces, per-CPU state, topology/NUMA, scheduler clock, and debugfs tuning knobs; integration role is the architecture-specific contended lock path exported to the kernel. Main risks are memory-ordering bugs, stale qnode reuse, PV heuristics changing fairness/latency, and debugfs runtime retuning around `maybe_stealers` relying on `synchronize_rcu()`.
