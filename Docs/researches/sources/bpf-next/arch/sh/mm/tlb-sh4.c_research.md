# Research: sources/bpf-next/arch/sh/mm/tlb-sh4.c

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/mm/tlb-sh4.c`
- Purpose: SH-4 TLB backend.
- Important symbols: `__update_tlb()` writes `PTEH`, optional `PTEA`, `PTEL`, then `ldtlb`; `local_flush_tlb_one()` uses UTLB associative write; `local_flush_tlb_all()` clears UTLB/ITLB arrays.
- Dependencies/integration: supports both legacy `CPU_HAS_PTEA` and `CONFIG_X2TLB` extended-mode `pte_high`.
- Risks/study notes: cache writethrough config forces `_PAGE_WT` in hardware flags; direct MMU array programming must run uncached.
