# Research: sources/bpf-next/tools/testing/selftests/pid_namespace/pid_max.c

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/pid_namespace/pid_max.c`
Purpose: validates `/proc/sys/kernel/pid_max` enforcement in simple and nested PID namespace configurations. Important symbols: `do_clone()` with manually allocated stack, callbacks `pid_max_cb`, `pid_max_nested_inner/outer`, `pid_max_nested_limit_inner/outer`, and tests `pid_max_simple`, `pid_max_nested_limit`, `pid_max_nested`. Dependencies/integration: relies on mount namespace isolation, remounting `/proc`, writing pid_max, and `wait_for_pid()` from `pidfd.h`. Risks/study notes: the logic depends on kernel PID reservation/wrapping semantics and carefully counted process slots; failure messages encode the intended namespace inheritance constraints.
