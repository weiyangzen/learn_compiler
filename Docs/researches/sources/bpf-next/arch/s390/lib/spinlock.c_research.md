# Research: sources/bpf-next/arch/s390/lib/spinlock.c

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/lib/spinlock.c`
- Purpose: out-of-line implementation of s390 queued/classic spinlocks and rwlock wait paths, plus tunable retry behavior.
- Important symbols: `spin_retry` with boot param/sysctl plumbing; per-CPU `struct spin_wait` queue nodes; queued lock path (`arch_spin_lock_queued`), classic path (`arch_spin_lock_classic`), top-level `arch_spin_lock_wait`, `arch_spin_trylock_retry`, rwlock wait helpers, and `arch_spin_relax`.
- Dependencies: SMP/percpu/lowcore helpers, virtualization preemption detection (`arch_vcpu_is_preempted`, `smp_yield_cpu`), alternative instructions (`NIAI` facility 49), sysctl/init infrastructure.
- Integration role: provides the architecture-specific slow paths behind generic spin/rw locks, with special behavior when CPUs are virtualized or dedicated.
- Risks: lock word layout is encoded manually with bit masks/offsets. The queued path has nontrivial stealing and handoff rules, plus yield heuristics keyed to LPAR/virtual CPU state. Small mistakes would cause starvation or deadlock.
- Study notes: the code has two distinct performance models: queued locking for dedicated CPUs and classic spinning otherwise. That split is central to understanding the implementation.
