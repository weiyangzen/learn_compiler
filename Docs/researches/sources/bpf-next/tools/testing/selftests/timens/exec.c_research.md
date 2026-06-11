# Research: sources/bpf-next/tools/testing/selftests/timens/exec.c

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/timens/exec.c`
Purpose: validates that a forked+execed child sees the time namespace offset while the parent still sees host time. Important symbols are `OFFSET`, `_gettime(CLOCK_MONOTONIC, ...)` in both vDSO and syscall modes, and self-reexec via `/proc/self/exe`. Integration role: checks that vvar/vDSO data is refreshed correctly across `execve()` in a child created after `unshare_timens()`. Risks/study notes: the dual-purpose `argc > 1` mode is simple but easy to misread; exit status relies on the child re-running the same binary successfully.
