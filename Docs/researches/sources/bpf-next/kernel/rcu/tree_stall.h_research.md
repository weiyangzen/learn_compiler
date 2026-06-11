# Research: sources/bpf-next/kernel/rcu/tree_stall.h

Source group: `group-003930-241651623231`
Grouped report: `Docs/researches/groups/group-003930-241651623231_research.md`

## `sources/bpf-next/kernel/rcu/tree_stall.h`
- Purpose: Implements normal RCU CPU stall detection, reporting, sysctl/sysfs controls, notifier support, and associated forward-progress diagnostics.
- Important symbols/configuration: Runtime controls include `sysctl_panic_on_rcu_stall`, `sysctl_max_rcu_stall_to_panic`, `rcu_stall_count`, `rcu_cpu_stall_timeout`, `rcu_exp_cpu_stall_timeout`, `rcu_cpu_stall_suppress`, `rcu_kick_kthreads`, and `csd_lock_suppress_rcu_stall`. Core timing helpers are `rcu_jiffies_till_stall_check()`, `rcu_exp_jiffies_till_stall_check()`, `record_gp_stall_check_time()`, and `rcu_cpu_stall_reset()`. Reporting funnels through `check_cpu_stall()`, `print_cpu_stall()`, and `print_other_cpu_stall()`.
- Dependencies: Uses sysctl/sysfs init hooks, panic notifiers, irq_work (`rcu_iw_handler()`), console emergency sections, KVM paravirt pause checks, scheduler task dumping, per-CPU `rcu_data`, `rcu_state`, and leaf-node iteration helpers. Under `CONFIG_PREEMPT_RCU`, task-blocker introspection uses `task_call_func()` and `rnp->gp_tasks`.
- Integration role: This is RCU’s watchdog/diagnostic layer. It timestamps grace periods, checks whether CPUs/tasks have failed to report QS in time, emits rich state dumps, can panic after repeated stalls, and exposes stall state to external notifiers and debugging interfaces like sysrq.
- Risks: Stall detection must avoid false positives while still catching real hangs. The code uses multiple ordered reads of `gp_seq`, `jiffies_stall`, and `gp_start` explicitly to avoid racing GP transitions. Diagnostic paths also run in already bad states, so excessive locking or printing while holding locks is carefully limited but still inherently disruptive.
- Study notes: Start with `check_cpu_stall()` because it ties together timing, memory-ordering checks, self vs remote stall handling, and post-report state updates. Then read the reporting helpers to see what per-CPU/per-task evidence the subsystem considers authoritative.
