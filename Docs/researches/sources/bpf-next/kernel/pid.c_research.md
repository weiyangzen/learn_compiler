# Research: sources/bpf-next/kernel/pid.c

Source group: `group-003923-4f790ff763ce`
Grouped report: `Docs/researches/groups/group-003923-4f790ff763ce_research.md`

## `sources/bpf-next/kernel/pid.c`
- Purpose: PID object lifetime, ID allocation, task/PID association, pidfd helpers, and pid-namespace sysctl registration.
- Important symbols: `alloc_pid()`, `free_pid()`, `put_pid()`, `find_pid_ns()`, `pid_task()`, `get_task_pid()`, `pidfd_get_task()`, `SYSCALL_DEFINE2(pidfd_open, ...)`, `SYSCALL_DEFINE3(pidfd_getfd, ...)`.
- Core mechanics: PID numbers are allocated from namespace-local IDRs under `pidmap_lock`; a single `struct pid` stores one `upid` per namespace level and hashed task lists per `PIDTYPE_*`.
- Dependencies: pidfs hooks, namespace active-reference accounting (`ns_ref_active_get/put`), tasklist lock + RCU for attachment/lookup, sysctl tables rooted in the active PID namespace.
- Integration role: connects process identity, namespace-local numbering, proc/sysctl visibility, and pidfd-based task/file-descriptor operations.
- Risks and study notes: `alloc_pid()` does multilevel allocation and has nuanced retry behavior for `idr_preload()` under lock. PID visibility is delayed until `idr_replace()` publishes the fully initialized object. `free_pid()` wakes the namespace reaper as counts shrink.
