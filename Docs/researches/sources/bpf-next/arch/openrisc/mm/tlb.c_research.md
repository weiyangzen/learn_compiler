# Research: sources/bpf-next/arch/openrisc/mm/tlb.c

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/mm/tlb.c`
- Purpose: local TLB invalidation, `switch_mm`, and MMU-context stubs.
- Important symbols: `local_flush_tlb_all/page/range/mm`, `switch_mm`, `init_new_context`, `destroy_context`, macros deriving TLB set counts from MMU config.
- Dependencies/integration: uses SPR TLB regs and `current_pgd`; SMP wrappers call these locals.
- Risks/study notes: `local_flush_tlb_mm()` currently punts to flush-all due to unresolved bugs. `NUM_DTLB_SETS` mistakenly reads `SPR_IMMUCFGR` rather than `SPR_DMMUCFGR`, suggesting copy/paste fragility.
