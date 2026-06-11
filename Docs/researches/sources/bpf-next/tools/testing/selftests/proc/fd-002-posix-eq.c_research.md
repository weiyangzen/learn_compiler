# Research: sources/bpf-next/tools/testing/selftests/proc/fd-002-posix-eq.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/proc/fd-002-posix-eq.c`
Purpose: confirms opening `/proc/self/fd/<fd>` and `/proc/thread-self/fd/<fd>` yields the same file as the original descriptor. It compares `st_dev`/`st_ino` across the original and reopened descriptors. Integration role: ensures procfs fd reopening semantics align with POSIX expectations. Risks/study notes: narrow but clear semantic test.
