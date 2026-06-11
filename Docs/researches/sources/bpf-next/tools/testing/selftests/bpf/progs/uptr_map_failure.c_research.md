# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/uptr_map_failure.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uptr_map_failure.c`
Purpose: map-definition-only rejection tests for invalid `uptr`-containing task storage value layouts. Important symbols: three task-storage maps using `large_uptr`, `empty_uptr`, and `kstruct_uptr`. Integration role: loader/verifier should reject based on value type metadata. Risks/study: no code paths; type layout is the test.
