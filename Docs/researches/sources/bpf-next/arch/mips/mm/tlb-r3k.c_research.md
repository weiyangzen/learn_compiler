# Research: sources/bpf-next/arch/mips/mm/tlb-r3k.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mm/tlb-r3k.c`
- Purpose: R2000/R3000-style TLB maintenance and refill setup.
- Important symbols/config: implements `local_flush_tlb_*`, `__update_tlb()`, `add_wired_entry()`, and `tlb_init()`. Uses ASID-aware probing, explicit `BARRIER` nops, and a reserved wired-entry floor of 8.
- Dependencies/integration: depends on `cpu_context()`, `drop_mmu_context()`, CP0 entry registers, and `build_tlb_refill_handler()` from `tlbex.c`.
- Risks/study notes: direct CP0 programming plus hand-managed hazards make this fragile. `__update_tlb()` skips debugger-induced faults by checking `current->active_mm`.
