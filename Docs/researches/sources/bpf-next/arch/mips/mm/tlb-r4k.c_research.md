# Research: sources/bpf-next/arch/mips/mm/tlb-r4k.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mm/tlb-r4k.c`
- Purpose: R4000-style TLB maintenance, wired-entry support, hugepage capability probing, PM restore, and TLB uniquification.
- Important symbols/config: `local_flush_tlb_*` handle MMID/non-MMID, HTW stop/start, FTLB invalidation, and Loongson micro-TLB flushing. `__update_tlb()` handles normal and huge PMD-leaf entries. `add_wired_entry()`, `add_temporary_entry()`, `has_transparent_hugepage()`, `r4k_tlb_uniquify*()`, and `r4k_tlb_configure()` are the core setup pieces. `ntlb=` boot parameter can restrict visible TLB entries.
- Dependencies/integration: central runtime TLB implementation for many MIPS CPUs; integrates with CPU PM via notifier and with handler synthesis via `build_tlb_refill_handler()`.
- Risks/study notes: dense hazard management and many CPU-feature branches. `r4k_tlb_uniquify()` exists to avoid firmware-installed TLB conflicts; that boot handoff behavior is a key study point.
