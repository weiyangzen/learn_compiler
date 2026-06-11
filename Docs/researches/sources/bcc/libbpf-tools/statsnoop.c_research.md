# Research: sources/bcc/libbpf-tools/statsnoop.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/statsnoop.c`
User-space front end for stat tracing. It loads the CO-RE skeleton, disables missing tracepoints individually, reconstructs relative paths using `/proc/<pid>/fd` and `/proc/<pid>/cwd`, and prints optional timestamps/syscall names. Important symbols are `sys_names[]`, `proc_fd_pathname()`, and the per-tracepoint autoload gating; the notable study point is that pathname reconstruction is best-effort and inherently racy if the task exits or closes FDs before user space resolves them.
