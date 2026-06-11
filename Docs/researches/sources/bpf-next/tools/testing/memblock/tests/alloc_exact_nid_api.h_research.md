# Research: sources/bpf-next/tools/testing/memblock/tests/alloc_exact_nid_api.h

Source group: `group-004571-3ab8bf3ed623`
Grouped report: `Docs/researches/groups/group-004571-3ab8bf3ed623_research.md`

## `sources/bpf-next/tools/testing/memblock/tests/alloc_exact_nid_api.h`
Purpose: interface and NUMA-conditional wrapper for exact-NID tests. Important symbols: `memblock_alloc_exact_nid_checks()`, `__memblock_alloc_exact_nid_numa_checks()`, and inline `memblock_alloc_exact_nid_numa_checks()` that compiles to no-op when `CONFIG_NUMA` is absent.

Dependency is `common.h` and the `CONFIG_NUMA` preprocessor contract. Integration role is hiding NUMA feature gating from callers. Risk/study note: the wrapper ignores the callee’s return value and always returns `0`.
