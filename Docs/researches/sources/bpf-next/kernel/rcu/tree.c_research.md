# Research: sources/bpf-next/kernel/rcu/tree.c

Source group: `group-003929-58d12a76f8e6`
Grouped report: `Docs/researches/groups/group-003929-58d12a76f8e6_research.md`

## `sources/bpf-next/kernel/rcu/tree.c`
- Purpose: main Tree RCU runtime for normal grace periods, callback queuing/execution, synchronize/poll/barrier APIs, CPU hotplug hooks, and boot/runtime initialization.
- Important symbols:
  - `rcu_state`: global coordinator for GP sequencing, kthreads, barrier state, expedited state, hotplug/offload sync, and synchronize_rcu waiter lists.
  - `DEFINE_PER_CPU_SHARED_ALIGNED(struct rcu_data, rcu_data)`: per-CPU state for GP participation, callback segments, dynticks/EQS tracking, nocb, per-CPU kthreads, and diagnostics.
  - GP engine: `rcu_gp_kthread()`, `rcu_gp_init()`, `rcu_gp_fqs_loop()`, `rcu_gp_cleanup()`, `rcu_start_this_gp()`, `rcu_future_gp_cleanup()`.
  - Callback path: `call_rcu()`, `call_rcu_hurry()`, `__call_rcu_common()`, `call_rcu_core()`, `rcu_accelerate_cbs*()`, `rcu_advance_cbs()`, `rcu_do_batch()`.
  - Reader/waiter APIs: `synchronize_rcu()`, `start_poll_synchronize_rcu*()`, `poll_state_synchronize_rcu*()`, `cond_synchronize_rcu*()`, `rcu_barrier()`.
  - CPU lifecycle: `rcutree_prepare_cpu()`, `rcutree_report_cpu_starting()`, `rcutree_report_cpu_dead()`, `rcutree_online_cpu()`, `rcutree_offline_cpu()`, `rcutree_migrate_callbacks()`.
- Configuration and tunables: many `module_param*()` knobs control tree dump, `use_softirq` vs `rcuc` kthreads, fanout geometry, GP debug delays, callback batching (`blimit`, `qhimark`, `qlowmark`, `qovld`), FQS timing, scheduler-QS timing, lazy callbacks, and direct `rcu_barrier` triggering.
- Dependencies: relies on `tree.h` data structures, `tree_exp.h` expedited GP code, `tree_stall.h` stall detection, `tree_nocb.h` offloaded-callback support, `tree_plugin.h` flavor-specific hooks, plus core kernel subsystems like context tracking, tick/nohz, workqueues, irq_work, scheduler, CPU hotplug, tracing, and lockdep.
- Integration role: this file is the concrete backend for exported Tree RCU symbols (`call_rcu`, `synchronize_rcu`, `rcu_barrier`, GP sequence accessors, torture hooks). It bridges per-CPU callback producers and reader quiescent states into a hierarchical `rcu_node` combining tree.
- Risks:
  - Correctness depends on subtle lockless ordering with `READ_ONCE/WRITE_ONCE`, release/acquire pairs, and cross-lock barrier chains.
  - CPU hotplug handling is race-sensitive; several comments call out strict ordering between `gp_seq` advancement and online/offline mask updates.
  - The synchronize_rcu waiter-list path (`srs_next`, wait-head dummy nodes, cleanup work) is compact but intricate and easy to misread.
  - Behavior diverges across configs: `CONFIG_PREEMPT_RCU`, `CONFIG_RCU_NOCB_CPU`, `CONFIG_NO_HZ_FULL`, `CONFIG_RCU_STRICT_GRACE_PERIOD`, `CONFIG_RCU_LAZY`.
- Study notes:
  - Trace the normal GP lifecycle first: request via `rcu_start_this_gp()` -> `rcu_gp_init()` -> `rcu_gp_fqs_loop()` -> `rcu_gp_cleanup()`.
  - Then trace one callback from `call_rcu()` through segmented callback list acceleration, GP assignment, `RCU_DONE_TAIL`, and `rcu_do_batch()`.
  - Keep the three layers straight: `rcu_state` global, `rcu_node` hierarchical aggregation, `rcu_data` per-CPU execution state.
