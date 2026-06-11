# Research: sources/bpf-next/kernel/rcu/tree_exp.h

Source group: `group-003929-58d12a76f8e6`
Grouped report: `Docs/researches/groups/group-003929-58d12a76f8e6_research.md`

## `sources/bpf-next/kernel/rcu/tree_exp.h`
- Purpose: expedited grace-period implementation layered on top of Tree RCU, including start/end sequencing, CPU selection/IPI forcing, wait/wake coordination, and polled expedited helpers.
- Important symbols:
  - Sequence helpers: `rcu_exp_gp_seq_start()`, `rcu_exp_gp_seq_end()`, `rcu_exp_gp_seq_snap()`, `rcu_exp_gp_seq_done()`.
  - Tree setup: `sync_exp_reset_tree_hotplug()`, `sync_exp_reset_tree()`, `sync_rcu_exp_done*()`.
  - Reporting path: `rcu_report_exp_rdp()`, `rcu_report_exp_cpu_mult()`, `__rcu_report_exp_rnp()`.
  - Funnel/serialization: `exp_funnel_lock()`, `rcu_state.exp_mutex`, per-node `exp_seq_rq`, `exp_wq[]`, `exp_lock`.
  - CPU selection/wait path: `__sync_rcu_exp_select_node_cpus()`, `sync_rcu_exp_select_cpus()`, `synchronize_rcu_expedited_wait*()`, `rcu_exp_wait_wake()`, `synchronize_rcu_expedited()`.
  - Polled expedited support: `sync_rcu_do_polled_gp()`, `start_poll_synchronize_rcu_expedited*()`, `cond_synchronize_rcu_expedited*()`.
- Configuration-sensitive behavior:
  - `CONFIG_PREEMPT_RCU` changes `rcu_exp_handler()` substantially: preemptible builds track blocked reader tasks and defer reporting through `rcu_read_unlock`, while non-preempt builds only need CPU-side quiescent states.
  - `CONFIG_NO_HZ_FULL` adds forced tick dependencies for reluctant CPUs during expedited waits.
- Dependencies: directly consumes `tree.h` structures and normal polling helpers from `tree.c`; depends on scheduler/IPI primitives, context-tracking snapshots, task dumping, stall reporting, and per-node kthread workers started by the main runtime.
- Integration role: provides the “brute-force” fast path used by `synchronize_rcu_expedited()` and the expedited half of the full polling API. It reuses the same hierarchy but with separate `expmask`/`exp_tasks` state and distinct serialization.
- Risks:
  - The funnel-lock/waitqueue scheme is compact but subtle; correctness depends on sequence snapshots and per-node wake ordering.
  - CPU selection races against hotplug and EQS transitions; the code retries failed IPIs and falls back to reporting offline CPUs manually.
  - Expedited waits can perturb system latency by IPIing CPUs and forcing ticks.
- Study notes:
  - Read this as a separate GP engine: select participants, force/report expedited QS, wait on root completion, then wake piggybackers.
  - Compare `expmask` handling here with `qsmask` handling in normal GPs to understand the shared design and where expedited mode shortcuts it.
