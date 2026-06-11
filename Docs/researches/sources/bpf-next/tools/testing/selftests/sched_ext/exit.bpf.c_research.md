# Research: sources/bpf-next/tools/testing/selftests/sched_ext/exit.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/exit.bpf.c`
Purpose: verifies clean `scx_bpf_exit()` from multiple callback sites. Important symbols: rodata `exit_point`, `EXIT_CLEANLY()` macro, DSQ `DSQ_ID`, and callbacks that conditionally exit from `select_cpu`, `enqueue`, `dispatch`, `enable`, `init_task`, or sleepable `init`. Dependencies/integration: shares enum values via `exit_test.h` and records UEI on exit. Study note: this probes many scheduler lifecycle points with the same skeleton, making it a good reference for allowable exit contexts.
