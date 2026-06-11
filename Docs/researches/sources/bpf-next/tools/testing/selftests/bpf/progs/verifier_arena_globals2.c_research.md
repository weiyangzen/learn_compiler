# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_arena_globals2.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_arena_globals2.c`
Purpose: complementary arena-global test where globals fill the entire arena from offset `0`. Important symbols: `arena`, `char __arena global_data[...]`, and `check_reserve2`. Dependencies/integration: `bpf_arena_reserve_pages()` should fail on the first page because globals already occupy it. Risks/study: specifically covers the offset-zero edge case.
