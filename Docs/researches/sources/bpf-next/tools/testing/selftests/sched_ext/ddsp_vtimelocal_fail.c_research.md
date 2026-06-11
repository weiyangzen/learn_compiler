# Research: sources/bpf-next/tools/testing/selftests/sched_ext/ddsp_vtimelocal_fail.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/ddsp_vtimelocal_fail.c`
Purpose: userspace harness asserting the above invalid vtime-local dispatch causes `SCX_EXIT_ERROR`. Dependencies/integration: standard sched_ext skeleton + `scx_test.h`. Study note: sleep-based wait assumes ejection is prompt.
