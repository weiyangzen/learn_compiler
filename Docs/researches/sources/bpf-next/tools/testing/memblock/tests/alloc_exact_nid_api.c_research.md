# Research: sources/bpf-next/tools/testing/memblock/tests/alloc_exact_nid_api.c

Source group: `group-004571-3ab8bf3ed623`
Grouped report: `Docs/researches/groups/group-004571-3ab8bf3ed623_research.md`

## `sources/bpf-next/tools/testing/memblock/tests/alloc_exact_nid_api.c`
Purpose: tests specifically for `memblock_alloc_exact_nid_raw()`, especially NUMA-constrained semantics. Important items are `FUNC_NAME`, shared `node_fractions[]`, top-down/bottom-up NUMA scenario checks, and the public drivers `__memblock_alloc_exact_nid_numa_checks()` and `memblock_alloc_exact_nid_checks()`.

Dependencies include `alloc_nid_api.h` for shared range checks and the common test harness for NUMA memory setup. Integration role is separating “exact node” expectations from the fallback-permitted `alloc_nid` behavior. Risks/study notes: unlike `alloc_nid_api.c`, these tests generally expect no fallback outside the requested node; that distinction is central when studying memblock NUMA policy.
