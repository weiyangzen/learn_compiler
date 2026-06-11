# Research: sources/bpf-next/arch/csky/abiv1/inc/abi/cacheflush.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv1/inc/abi/cacheflush.h`
- Purpose: ABI v1 cacheflush API surface/macros.
- Key symbols/config: declares `flush_dcache_page/folio`; most flush macros map to full-cache operations; `copy_to_user_page()` flushes globally after memcpy.
- Dependencies/integration: included via `asm/cacheflush.h`.
- Risks: many operations are intentionally overbroad; comment admits `flush_cache_range` is imperfect for `current_mm != vma->mm`.
- Study notes: good summary of v1 cache model limitations.
