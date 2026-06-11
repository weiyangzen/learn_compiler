# Research: sources/bpf-next/tools/testing/selftests/sched_ext/exit_test.h

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/exit_test.h`
Purpose: shared enum contract between BPF and userspace for exit-point selection. Key symbol: `enum exit_test_case` ordering from `EXIT_SELECT_CPU` through `EXIT_INIT`. Integration: ABI-like header because both sides depend on numeric enum stability. Study note: changing enum order changes test semantics.
