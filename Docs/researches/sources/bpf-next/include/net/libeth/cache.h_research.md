# Research: sources/bpf-next/include/net/libeth/cache.h

Source group: `group-003834-3d488ba2ccbd`
Grouped report: `Docs/researches/groups/group-003834-3d488ba2ccbd_research.md`

## `sources/bpf-next/include/net/libeth/cache.h`
Provides compile-time cacheline-layout assertion macros for libeth structs, including per-group size checks and whole-struct checks across one to three cacheline groups. It depends only on cache/alignment helpers and integrates as a correctness/performance guard for libeth data-structure layout, especially on 64-bit 64-byte-cacheline systems where equality rather than upper-bound is enforced. Risk is low but these are architecture-sensitive invariants; study how `__cacheline_group_begin__/end__*` markers are expected to be placed in consuming structs.
