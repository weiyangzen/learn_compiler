# Research: sources/bpf-next/tools/testing/memblock/tests/alloc_nid_api.c

Source group: `group-004571-3ab8bf3ed623`
Grouped report: `Docs/researches/groups/group-004571-3ab8bf3ed623_research.md`

## `sources/bpf-next/tools/testing/memblock/tests/alloc_nid_api.c`
Purpose: large test matrix for `memblock_alloc_try_nid`, `memblock_alloc_try_nid_raw`, and exact-range reuse via shared flagging. Important symbols are `alloc_nid_test_flags`, `get_memblock_alloc_nid_name()`, `run_memblock_alloc_nid()`, `node_fractions[]`, the range-test driver `memblock_alloc_nid_range_checks()`, NUMA driver `__memblock_alloc_nid_numa_checks()`, and top-level `memblock_alloc_nid_checks()`.

Dependencies are the common harness, NUMA setup helpers, and the linked memblock allocator implementations. Integration role is the most detailed visible specification of fallback behavior: exact-NID requests can degrade to `NUMA_NO_NODE`, top-down and bottom-up policies differ, and raw/exact flags alter both memory-content assertions and API selection. Risks/study notes: the file is dense but valuable; many scenarios hinge on reserved-region ordering and on the distinction between “requested node” vs “first/last fitting node after fallback.”
