# Research: sources/bpf-next/arch/powerpc/kernel/exceptions-64e.S

Source group: `group-000819-b0a3fb2b2482`
Grouped report: `Docs/researches/groups/group-000819-b0a3fb2b2482_research.md`

## `sources/bpf-next/arch/powerpc/kernel/exceptions-64e.S`
- Purpose: implements 64-bit Book3E exception vectors, common save/restore machinery, masked-interrupt replay, special-level exception nesting, and early boot TLB setup.
- Important symbols: `special_reg_save`, `ret_from_level_except`, `ret_from_crit_except`, `ret_from_mc_except`; macro families `EXCEPTION_PROLOG`, `EXCEPTION_COMMON`, `MASKABLE_EXCEPTION`; vector table at `interrupt_base_book3e`; boot/TLB entry points `initial_tlb_book3e`, `start_initialization_book3e`, `book3e_secondary_core_init`, `__setup_base_ivors`.
- Configuration/dependencies: depends on PACA layouts, BookE/Book3E SPRs, KVM hooks (`DO_KVM`), MMU/TLB hardware, feature fixups, watchdog/doorbell/Altivec config, and numerous C handlers (`do_IRQ`, `do_page_fault`, `program_check_exception`, etc.).
- Integration role: this is the architecture boundary for trap entry/exit, interrupt masking behavior, and initial MMU state establishment before higher-level kernel code runs.
- Risks: the code is highly macro-compressed and position-sensitive; special exception nesting relies on explicitly saving/restoring SRR/SPRG/MAS state; the A2 TLB init block has a documented “no branches between labels” constraint because firmware/SCOM can copy the instruction stream raw; bad-stack trampolines and restart-table logic are fragile by design.
- Study notes: `CHECK_NAPPING()` rewrites return NIP for idle wakeups; maskable interrupts can be deferred without full handling when soft-masked; TLB setup handles both classic and HES/A2-style flows.
