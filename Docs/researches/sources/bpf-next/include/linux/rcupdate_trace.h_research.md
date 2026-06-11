# Research: sources/bpf-next/include/linux/rcupdate_trace.h

Source group: `group-003806-dfad2a687614`
Grouped report: `Docs/researches/groups/group-003806-dfad2a687614_research.md`

## `sources/bpf-next/include/linux/rcupdate_trace.h`
Purpose: tracing-specialized RCU read-side API layered on a `srcu_struct` (`rcu_tasks_trace_srcu_struct`) and enabled by `CONFIG_TASKS_TRACE_RCU`. It exposes non-nesting (`rcu_read_lock_tasks_trace`) and task-nesting (`rcu_read_lock_trace`) reader APIs plus grace-period/callback helpers (`call_rcu_tasks_trace`, `synchronize_rcu_tasks_trace`, `rcu_barrier_tasks_trace`, `rcu_tasks_trace_expedite_current`).

Important symbols/config: lockdep integration via `rcu_try_lock_acquire`/`srcu_lock_release`, conditional `smp_mb()` ordering when `CONFIG_TASKS_TRACE_RCU_NO_MB` is not set, and per-task fields `current->trc_reader_nesting` / `trc_reader_scp`. If the feature is disabled, selected symbols still exist but `BUG()` at runtime because BPF JIT may still form their addresses.

Dependencies/integration: depends on SRCU fastpaths from `rcupdate.h`, current task state from `sched.h`, and `DEFINE_LOCK_GUARD_0` from `cleanup.h` to provide an RAII-style `rcu_tasks_trace` guard. Risk areas are memory-ordering subtleties, interrupt nesting around `trc_reader_*`, and the deliberate disabled-config `BUG()` stubs.

Study notes: distinguish the two reader APIs carefully: one returns a `srcu_ctr __percpu *` cookie, the other hides state in `task_struct` to support nesting.
