# Research: sources/bpf-next/kernel/exit.c

Source group: `group-003913-446f8c38920b`
Grouped report: `Docs/researches/groups/group-003913-446f8c38920b_research.md`

## `sources/bpf-next/kernel/exit.c`
Purpose: process and thread exit, parent notification, reparenting, wait-family syscalls, and related bookkeeping for task teardown.

Important symbols/configuration:
- Exit controls: `oops_limit`, `oops_count`, sysctl/sysfs exposure.
- Teardown core: `do_exit()`, `release_task()`, `__exit_signal()`, `exit_mm()`, `exit_notify()`, `make_task_dead()`, `do_group_exit()`.
- Reparenting/orphan logic: `find_child_reaper()`, `find_new_reaper()`, `forget_original_parent()`, `kill_orphaned_pgrp()`.
- Wait implementation: `wait_task_zombie()`, `wait_task_stopped()`, `wait_task_continued()`, `wait_consider_task()`, `__do_wait()`, `do_wait()`, `kernel_waitid()`, `kernel_wait4()`.
- Task lifetime tail: `delayed_put_task_struct()`, `put_task_struct_rcu_user()`.

Dependencies/integration:
- Central scheduler/MM/signal/fs/cgroup/perf integration point during task death.
- Explicit hooks into `perf_event_exit_task()` and `flush_ptrace_hw_breakpoint(tsk)`, tying this file to the perf and hardware-breakpoint code in this work item.
- Exposes syscall implementations for `exit`, `exit_group`, `wait4`, `waitid`, compat variants, and optional `waitpid`.

Risks:
- Ordering is critical: `perf_event_exit_task()` happens before `exit_mm()` because sampling may still dereference `->mm`.
- Parent notification and zombie reaping are lock-sensitive and intentionally interleave with `tasklist_lock`, sighand locks, and RCU.
- `make_task_dead()` is the catastrophic fallback path after oopses; it has to repair IRQ/preempt state well enough to reach `do_exit()` or panic.
- Wait semantics are intricate around ptrace, clone children, zombie thread-group leaders, and `WNOWAIT`/`WCONTINUED` interactions.

Study notes:
- `do_exit()` is best read as a carefully ordered teardown pipeline: mark exiting, stop observability hooks, tear down mm/resources, notify/reap relationships, then hand final death to scheduler/RCU.
- The wait side is almost a separate subsystem embedded in the same file; `wait_consider_task()` is the main policy combiner for zombie/stopped/continued states.
