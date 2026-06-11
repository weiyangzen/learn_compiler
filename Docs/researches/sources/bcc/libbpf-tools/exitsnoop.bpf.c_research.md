# Research: sources/bcc/libbpf-tools/exitsnoop.bpf.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/exitsnoop.bpf.c`
- Purpose/role: hooks `sched_process_exit` and emits process/thread exit metadata and lifetime.
- Key points: rodata controls cgroup/PID filtering, failed-only mode, and process-vs-thread mode; the handler reads `task->exit_code`, `task->start_time`, and parent TGID, then emits `struct event`. Risks/study notes: “failed” is defined purely as nonzero `exit_code`, and process mode drops thread exits by checking `pid != tid`.
