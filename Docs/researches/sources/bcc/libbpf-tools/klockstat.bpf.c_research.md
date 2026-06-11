# Research: sources/bcc/libbpf-tools/klockstat.bpf.c

Source group: `group-000066-476ef6862744`
Grouped report: `Docs/researches/groups/group-000066-476ef6862744_research.md`

## `sources/bcc/libbpf-tools/klockstat.bpf.c`
Large kernel-side implementation for lock acquisition/hold profiling across mutexes and rwsems. It tracks contender state in `lockholder_map` keyed by `(task_id, lock_ptr)`, aggregates totals and maxima in `stat_map` keyed either by stack ID or task ID (`per_thread` mode), captures kernel stacks in `stack_map`, and optionally records task context (`nlmsg_type`, `ioctl`) from surrounding rtnetlink/ioctl functions via `task_states`. The helpers `lock_contended()`, `lock_acquired()`, `lock_released()`, `lock_aborted()`, and `account()` implement the timing lifecycle; the file provides both fentry/fexit and kprobe/kretprobe variants, including `_nested` functions for kernels with `CONFIG_DEBUG_LOCK_ALLOC`. Dependencies include CO-RE access to kernel structs, atomic builtins for shared aggregate updates, and shared `lock_stat` layout from `klockstat.h`. Risks/study notes: stack ID collisions are possible by design; `per_thread` changes map key semantics substantially; only traced lock APIs listed here are covered; task-state attribution is best-effort and may be absent when stack detail is not requested.
