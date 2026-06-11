# Research: sources/bpf-next/include/linux/pid.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/pid.h`
- Purpose: kernel internal PID object API, separating numeric PID values from durable kernel references.
- Important symbols/config: `struct upid`, `struct pid`, `RESERVED_PIDS`; pidfd helpers (`pidfd_pid()`, `pidfd_get_pid()`, `pidfd_prepare()`); lookup/allocation APIs (`find_pid_ns()`, `find_vpid()`, `alloc_pid()`, `free_pid()`); attachment helpers (`attach_pid()`, `change_pid()`); accessor macros and iteration macros.
- Dependencies/integration: depends on scheduler/task structures, RCU, hash/idr infrastructure, wait queues, pid namespaces, and pidfs metadata fields embedded in `struct pid`.
- Risks: concurrency and lifetime rules are critical. Comments explicitly distinguish when callers need `tasklist_lock` or `rcu_read_lock()`, and stale `task_struct` pointers must be guarded with `pid_alive()`.
- Study notes: the commentary at the top is the conceptual anchor: `struct pid` solves both PID reuse and `task_struct` lifetime cost problems. The iterator macros are subtle and worth reading carefully, especially the `PIDTYPE_PID` early-break behavior.
