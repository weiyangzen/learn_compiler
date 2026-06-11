# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_arena_globals1.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_arena_globals1.c`
Purpose: tests arena-backed global data placement near the end of the arena and relocation correctness. Important symbols: large mmapable `arena`, `volatile char __arena global_data[GLOBAL_PAGES][PAGE_SIZE]`, and programs `check_reserve1` and `check_relocation`. Dependencies/integration: uses `arena_base()` and `bpf_arena_reserve_pages()`. Risks/study: verifies libbpf/global-data relocation into arena space and that reserved non-global region stops at the expected offset.
