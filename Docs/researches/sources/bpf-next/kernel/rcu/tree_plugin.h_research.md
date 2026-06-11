# Research: sources/bpf-next/kernel/rcu/tree_plugin.h

Source group: `group-003930-241651623231`
Grouped report: `Docs/researches/groups/group-003930-241651623231_research.md`

## `sources/bpf-next/kernel/rcu/tree_plugin.h`
- Purpose: Supplies Tree RCU “plugin” logic that varies by configuration, especially preemptible vs non-preemptible RCU, blocked-reader handling, deferred quiescent-state reporting, NOCB lockdep-safe offload checks, and priority boosting.
- Important symbols/configuration: `rcu_rdp_is_offloaded()` is the central offload-state accessor with strict lockdep conditions. `rcu_bootup_announce_oddness()` reports non-default runtime/build settings. Under `CONFIG_PREEMPT_RCU`, key paths are `rcu_note_context_switch()`, `__rcu_read_lock()`, `__rcu_read_unlock()`, `rcu_read_unlock_special()`, `rcu_preempt_ctxt_queue()`, and blocked-task list management via `rnp->blkd_tasks`, `gp_tasks`, `exp_tasks`. Under `CONFIG_RCU_BOOST`, `rcu_boost()` and `rcu_boost_kthread()` implement reader priority boosting.
- Dependencies: Includes `rtmutex_common.h`; depends on `struct rcu_node`, `struct rcu_data`, task fields like `rcu_read_lock_nesting`, `rcu_read_unlock_special`, `rcu_blocked_node`, per-CPU `rcu_data`, IRQ work, scheduler hooks, and many external RCU helpers (`rcu_report_exp_rdp`, `rcu_report_unblock_qs_rnp`, `rcu_tasks_qs`, etc.).
- Integration role: This file is the policy/mechanics layer between generic Tree RCU core and scheduler/task behavior. It determines how read-side critical sections are tracked, how context switch and unlock paths report quiescent states, how blocked tasks are linked into `rcu_node` state, and how boosting is triggered when readers stall grace periods.
- Risks: The preemptible path is concurrency-dense and stateful. Bugs here would show up as missed QS reporting, grace periods waiting forever, or premature GP completion while blocked readers still exist. `rcu_read_unlock_special()` is especially delicate because it decides between immediate handling, softirq deferral, resched, and IRQ work depending on IRQ/preempt/BH state.
- Study notes: Read in two passes: first the `CONFIG_PREEMPT_RCU` branch, then the non-preemptible branch to see what complexity disappears. The decision table in `rcu_preempt_ctxt_queue()` is worth studying closely because it encodes GP/expedited-GP blocker ordering guarantees.
