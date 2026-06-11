# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_arena_large.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_arena_large.c`
Purpose: large-arena runtime/verifier suite for 4GB-scale allocation, reserved-page access, overlap rejection, mixed free of reserved+allocated pages, allocator gap-filling behavior, and large batch allocation. Important symbols: huge `arena`, tests `big_alloc1/2/3`, `access_reserved`, `request_partially_reserved`, `free_reserved`, helper `alloc_pages()`, and global `page[]`. Dependencies/integration: again gated by `__BPF_FEATURE_ADDR_SPACE_CAST`. Risks/study: useful for allocator algorithm behavior, guard-page semantics, and large request batching.
