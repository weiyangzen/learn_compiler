# Research: sources/bpf-next/tools/testing/selftests/proc/fd-003-kthread.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/proc/fd-003-kthread.c`
Purpose: verifies `/proc/$kthread/fd/` is empty and does not resolve bogus lookups. It locates a kernel thread by scanning `/proc/<pid>/stat` flags for `PF_KHTREAD`, opens its `fd` directory, checks only `.` and `..` appear, then confirms numeric lookups fail. Dependencies: procfs parsing and a raw `statx` syscall wrapper. Integration role: validates procfs exposure rules for kernel threads. Risks/study notes: comments admit pid search is heuristic; it starts at pid 2 and stops before 1024.
