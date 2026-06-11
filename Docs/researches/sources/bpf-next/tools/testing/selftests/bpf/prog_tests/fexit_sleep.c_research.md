# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fexit_sleep.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fexit_sleep.c`
- Purpose: regression test for safely detaching fentry/fexit programs while a traced syscall is in progress. It clones a child that does two `nanosleep()` calls, waits until entry count reaches two and exit count one, closes program FDs and detaches, kills the child, then verifies the bypassed `fexit` did not run again.
- Dependencies/integration: uses `fexit_sleep.lskel.h`, manual stack allocation with `mmap(MAP_STACK)`, `clone()`, and direct reads of BSS counters. Risks/study notes: explicitly timing- and trampoline-lifecycle-sensitive; comments document the intended kernel-side rewrite/freeing scenario.
