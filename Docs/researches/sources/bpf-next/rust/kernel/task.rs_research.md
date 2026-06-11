# Research: sources/bpf-next/rust/kernel/task.rs

Source group: `group-004168-38099af3c987`
Grouped report: `Docs/researches/groups/group-004168-38099af3c987_research.md`

## `sources/bpf-next/rust/kernel/task.rs`
Purpose: wraps `task_struct`/current-task access, sleep-state constants, and a few task/user identity helpers. Important symbols: `current!`, `Task`, `CurrentTask`, `Kuid`, constants like `MAX_SCHEDULE_TIMEOUT`, `TASK_INTERRUPTIBLE`, `TASK_NORMAL`, and methods such as `pid`, `uid/euid`, `signal_pending`, `get_pid_ns`, `tgid_nr_ns`, `wake_up`, `mm`, `active_pid_ns`, `group_leader`, plus `might_sleep()`. Integration role: foundational runtime/task context API used by sync primitives (`CondVar`), namespace/mm access, and driver code. Risks/study notes: `CurrentTask` invariants are strict and scope-sensitive, especially across `kthread_use_mm()` and exec/release transitions; several methods intentionally rely on task-current-only guarantees instead of RCU/refcounting; `might_sleep` is config-sensitive and also calls `might_resched()` unconditionally.
