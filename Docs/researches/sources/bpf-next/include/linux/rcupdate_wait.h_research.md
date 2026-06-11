# Research: sources/bpf-next/include/linux/rcupdate_wait.h

Source group: `group-003806-dfad2a687614`
Grouped report: `Docs/researches/groups/group-003806-dfad2a687614_research.md`

## `sources/bpf-next/include/linux/rcupdate_wait.h`
Purpose: helper API for asynchronously waiting on one or more RCU grace periods without open-coding callback/completion plumbing. `struct rcu_synchronize` packages an `rcu_head`, `completion`, and debug `rcu_gp_oldstate`.

Important symbols/config: `_wait_rcu_gp` macro builds local arrays of `call_rcu_func_t` callbacks and `rcu_synchronize` state; `synchronize_rcu_mult(...)` waits for multiple grace-period domains concurrently and special-cases `CONFIG_TINY_RCU`. `cond_resched_rcu()` temporarily drops/reacquires `rcu_read_lock()` only under debug-atomic-sleep or non-preemptible-RCU builds.

Dependencies/integration: depends on core RCU callback APIs from `rcupdate.h`, task states from `sched.h`, and `completion.h`. `has_rcu_reader_blocked()` inspects `current->rcu_node_entry` only for `CONFIG_PREEMPT_RCU`, so callers must treat it as a configuration-sensitive diagnostic.

Study notes: this header is mostly orchestration macros around out-of-line helpers (`wakeme_after_rcu`, `__wait_rcu_gp`), so real behavior lives elsewhere.
