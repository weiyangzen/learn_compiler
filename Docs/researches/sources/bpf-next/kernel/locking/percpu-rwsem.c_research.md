# Research: sources/bpf-next/kernel/locking/percpu-rwsem.c

Source group: `group-003921-8e3a10701592`
Grouped report: `Docs/researches/groups/group-003921-8e3a10701592_research.md`

## `sources/bpf-next/kernel/locking/percpu-rwsem.c`
- Purpose: implements per-CPU reader/writer semaphores optimized for cheap readers and serialized writers.
- Important symbols/config: `__percpu_init_rwsem()`, `percpu_free_rwsem()`, `__percpu_down_read_trylock()`, `percpu_down_write()`, `percpu_up_write()`, `percpu_rwsem_wait()`, `readers_active_check()`, and `per_cpu_sum()`. State is split between per-CPU `read_count`, global `block`, `rcuwait writer`, and waitqueue `waiters`.
- Dependencies: uses `alloc_percpu`, `rcu_sync`, `rcuwait`, waitqueues, lockdep, scheduler state transitions, and trace lock contention hooks.
- Integration role: readers run mostly per-CPU with preemption disabled; writers first block future readers via `block`, then wait until existing per-CPU counters drain.
- Risks: memory-ordering comments are essential here; correctness depends on matching barriers around `block` publication and reader count visibility. Wake function does lock stealing via trylock, so fairness is only FIFO-ish through the waitqueue.
- Study notes: the design is easiest to understand as “RCU-like reader admission plus explicit writer draining,” not as a traditional rwsem.
