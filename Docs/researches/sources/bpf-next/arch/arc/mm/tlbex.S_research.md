# Research: sources/bpf-next/arch/arc/mm/tlbex.S

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/mm/tlbex.S`
Purpose: fast-path I-TLB and D-TLB miss handlers in assembly, with architecture-specific save/restore strategy and fallback to the generic page-fault path. Important macros are `TLBMISS_FREEUP_REGS`, `TLBMISS_RESTORE_REGS`, `LOAD_FAULT_PTE`, `CONV_PTE_TO_TLB`, and `COMMIT_ENTRY_TO_MMU`; main entry points are `EV_TLBMissI`, `EV_TLBMissD`, and `do_slow_path_pf`. Dependencies are ARC exception registers, page-table layout macros, PAE40 layout differences, current-task/PGD access conventions, and MMU command registers. Integration role: this is the hot refill path that installs TLB entries without taking the full C exception path when the PTE is already present and permissions match. Risks/study notes: the code is highly sensitive to register-saving conventions, especially ARC700 SMP vs non-SMP scratch usage, and to the exact relationship between Linux PTE bits and hardware PD0/PD1 fields.
