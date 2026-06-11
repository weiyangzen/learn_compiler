# Research: sources/bpf-next/kernel/locking/locktorture.c

Source group: `group-003920-692d805656d2`
Grouped report: `Docs/researches/groups/group-003920-692d805656d2_research.md`

## `sources/bpf-next/kernel/locking/locktorture.c`
- Purpose: loadable torture-test module for many Linux lock primitives. It spawns writer/reader kthreads, optional CPU hotplug/shuffle/stutter helpers, optional `call_rcu()` chains, and periodically reports acquisition/failure stats.
- Important symbols/config: module/torture params control lock type, thread counts, nesting, affinity, RT boosting, hotplug cadence, shutdown, and stats. `struct lock_torture_ops` abstracts each lock flavor via init/exit/read/write/nested hooks; `cxt` holds runtime state and stats buffers.
- Lock implementations covered here: “busted” no-op lock, `spin_lock`, `spin_lock_irq`, `raw_spin_lock`, `raw_spin_lock_irq`, optional `raw_res_spin_lock*`, `rwlock`, `rwlock_irq`, `mutex`, `ww_mutex`, optional `rt_mutex`, `rwsem`, and `percpu_rwsem`. Nested mutex/rtmutex tests assign distinct `lock_class_key`s for up to `MAX_NESTED_LOCKS`.
- Integration role: exercises both locking behavior and lockdep/debug paths. `ww_mutex` setup uses one `DEFINE_WD_CLASS(torture_ww_class)` so all torture ww-mutexes share a class as intended. The writer path can skip the main lock when `nested_locks` is enabled to create richer chain topologies instead of always serializing through one central lock.
- Concurrency/test logic: writers/readers loop until `torture_must_stop()`, inject randomized delays, optionally change scheduling policy through `task_boost`, and update shared indicators `lock_is_write_held` / `lock_is_read_held` to detect obvious exclusivity failures. `lock_torture_stats_print()` summarizes max/min/total acquisitions and failures.
- RCU/hotplug support: `call_rcu_chain_init()/cleanup()` keep grace periods in flight to magnify stall visibility. Initialization optionally enables `torture_onoff`, `torture_shuffle`, `torture_shutdown`, and `torture_stutter`.
- Risks/study notes: shared booleans/counters are intentionally loose test instrumentation rather than strict proofs; some reads use `data_race()`. `cxt.cur_ops->flags` is shared in the ops struct, so correctness assumes each running test instance uses one lock type/module instance. The `ww_mutex` lock loop is subtle because it intentionally provokes and resolves `-EDEADLK`.
