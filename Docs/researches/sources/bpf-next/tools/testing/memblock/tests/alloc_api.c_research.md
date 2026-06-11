# Research: sources/bpf-next/tools/testing/memblock/tests/alloc_api.c

Source group: `group-004571-3ab8bf3ed623`
Grouped report: `Docs/researches/groups/group-004571-3ab8bf3ed623_research.md`

## `sources/bpf-next/tools/testing/memblock/tests/alloc_api.c`
Purpose: exhaustive behavioral tests for `memblock_alloc()` and `memblock_alloc_raw()` across top-down and bottom-up allocation modes. Important symbols include `alloc_test_flags`, `get_memblock_alloc_name()`, `run_memblock_alloc()`, dozens of scenario checks, and `memblock_alloc_checks_internal()`.

Dependencies are the common memblock test harness (`setup_memblock`, `ASSERT_*`, `run_top_down`, `dummy_physical_memory_*`) plus real memblock allocation APIs from linked kernel code. Integration role is validating region placement, merge behavior, accounting (`cnt`, `total_size`), and raw-vs-zeroed memory semantics. Risks/study notes: this file is effectively a spec for allocator heuristics; assertions depend heavily on region ordering and exact alignment behavior.
