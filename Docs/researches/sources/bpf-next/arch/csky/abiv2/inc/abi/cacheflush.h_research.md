# Research: sources/bpf-next/arch/csky/abiv2/inc/abi/cacheflush.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv2/inc/abi/cacheflush.h`
- Purpose: ABI v2 cacheflush API surface.
- Key symbols: most generic cache flush macros are no-ops; `flush_dcache_folio()` clears cleanliness bit; `copy_to_user_page()` performs targeted dcache writeback plus icache flush for executable VMAs.
- Dependencies/integration: paired with `abiv2/cacheflush.c`.
- Risks: relies on physical-cache properties to justify no-op generic flushes.
- Study notes: the contrast with v1 header explains major architectural cache-model changes.
