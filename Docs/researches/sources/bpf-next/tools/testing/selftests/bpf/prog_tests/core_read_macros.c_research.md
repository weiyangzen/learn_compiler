# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/core_read_macros.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/core_read_macros.c`
- Purpose: validates kernel/user `BPF_CORE_READ`-style access patterns using matching “real” and `___shuffled` callback-head structs. It seeds kernel-side and user-side input pointers/functions, attaches, triggers once, and checks four output addresses.
- Dependencies/integration: depends on `test_core_read_macros.skel.h` and BSS fields for input/output transfer. Risks/study notes: comments explain the fake `___shuffled` flavor convention; this is a good study file for how selftests bridge BPF CO-RE struct flavors with user-space memory layout.
