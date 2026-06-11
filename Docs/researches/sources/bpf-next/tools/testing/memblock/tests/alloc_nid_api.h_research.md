# Research: sources/bpf-next/tools/testing/memblock/tests/alloc_nid_api.h

Source group: `group-004571-3ab8bf3ed623`
Grouped report: `Docs/researches/groups/group-004571-3ab8bf3ed623_research.md`

## `sources/bpf-next/tools/testing/memblock/tests/alloc_nid_api.h`
Purpose: declarations and NUMA-conditional wrapper for NID allocator tests. Important symbols: `memblock_alloc_nid_checks()`, `memblock_alloc_exact_nid_range_checks()`, `__memblock_alloc_nid_numa_checks()`, and inline `memblock_alloc_nid_numa_checks()`.

Dependency is `common.h` and `CONFIG_NUMA`. Integration role is exposing the suite while hiding optional NUMA execution behind preprocessor guards. Risk/study note: like the exact-NID header, the wrapper discards callee return values and normalizes to `0`.
