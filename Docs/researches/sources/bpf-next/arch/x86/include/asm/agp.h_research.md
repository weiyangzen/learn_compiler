# Research: sources/bpf-next/arch/x86/include/asm/agp.h

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/include/asm/agp.h`
- Purpose: x86 AGP/GART cacheability helpers.
- Important symbols/config: `map_page_into_agp`, `unmap_page_from_agp`, `flush_agp_cache()`.
- Dependencies/integration: relies on page attribute helpers and `wbinvd()`.
- Risks/study notes: the key rule is avoiding conflicting cacheability aliases for the same page; this header encodes that policy in simple macros.
