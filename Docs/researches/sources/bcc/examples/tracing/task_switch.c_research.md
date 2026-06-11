# Research: sources/bcc/examples/tracing/task_switch.c

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/tracing/task_switch.c`
Purpose: kernel-side half of a context-switch counter keyed by previous PID and current PID. It is designed to be loaded from `task_switch.py`.

Important symbols/configuration: `struct key_t { u32 prev_pid; u32 curr_pid; }` indexes `BPF_HASH(stats, ..., 1024)`; `count_sched()` reads `prev->pid` and current PID from `bpf_get_current_pid_tgid()`. Explicit `lookup_or_try_init` plus increment avoids using the convenience macro.

Dependencies/integration/risk/study notes: depends on being attached to a scheduler switch function where `prev` is a `struct task_struct *`. `curr_pid` uses the low 32 bits of `bpf_get_current_pid_tgid()`, which is TGID in many BCC examples only when shifted; here it captures the thread ID portion.
