# Research: sources/bpf-next/arch/sh/mm/tlb-sh3.c

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/mm/tlb-sh3.c`
- Purpose: SH-3 TLB backend.
- Important symbols: `__update_tlb()` combines VPN and ASID in `PTEH`; `local_flush_tlb_one()` can use page-associative mode if supported; `local_flush_tlb_all()` toggles flush bit in `MMUCR`.
- Dependencies/integration: selected for SH3 MMU builds.
- Risks/study notes: `local_flush_tlb_one()` depends on current ASID also being in `PTEH`; hardware variation around page-associative lookup is handled by CPU flag.
