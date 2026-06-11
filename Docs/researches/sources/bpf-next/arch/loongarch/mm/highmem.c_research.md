# Research: sources/bpf-next/arch/loongarch/mm/highmem.c

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/mm/highmem.c`
- Purpose: highmem TLB flush helper for `kmap`.
- Important symbols: exported `kmap_flush_tlb()` simply calls `flush_tlb_one(addr)`.
- Dependencies/integration: only built with `CONFIG_HIGHMEM`; plugs arch behavior into generic highmem code.
- Risks/study notes: intentionally tiny glue file.
