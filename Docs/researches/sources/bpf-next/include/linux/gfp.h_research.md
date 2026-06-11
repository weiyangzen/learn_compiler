# Research: sources/bpf-next/include/linux/gfp.h

Source group: `group-003759-1234ac02f2b3`
Grouped report: `Docs/researches/groups/group-003759-1234ac02f2b3_research.md`

## `sources/bpf-next/include/linux/gfp.h`
Purpose: main kernel page-allocation API header layering policy helpers and user-facing alloc/free wrappers on top of GFP type bits. Key symbols/configuration: zone/migratetype decoding (`gfp_zone()`, `gfp_migratetype()`), blocking/spinning checks, nested-allocation masking, alloc/free entrypoints (`alloc_pages*`, `folio_alloc*`, bulk/contig variants), and numerous config splits for NUMA/highmem/CMA/compaction. Dependencies/integration: central MM interface touching zones, nodemasks, mempolicy, folios/pages, alloc-tag hooks, and cpuhp/page allocator init. Risks/study notes: many helpers are policy-sensitive rather than mere wrappers; the distinction between reclaim/blocking/spinning and the zonemask validation tables is easy to misuse, and macros wrap profiling hooks around the actual `_noprof` entrypoints.
