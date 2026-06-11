# Research: sources/bpf-next/arch/riscv/kernel/head.S

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/head.S`
- Purpose: kernel image header, early boot entry for boot CPU and secondaries, MMU relocation, spinwait boot lottery, M-mode register/PMP reset, and early trap vector setup.
- Important symbols: `_start`, `_start_kernel`, `relocate_enable_mmu`, `secondary_start_sbi`, `.Lsecondary_start_common`, `.Lsetup_trap_vector`, `reset_regs`.
- Dependencies: boot protocol constants, EFI PE header macro, page table setup, SBI, shadow call stack, optional built-in DTB, vector/FPU CSR state.
- Integration role: first executed architecture code after firmware transfers control.
- Risks: heavily config-dependent and sequencing-critical. Boot paths diverge for EFI, M-mode, MMU, SBI, SMP, and spinwait. Secondary handoff consumes boot data published by CPU ops.
- Study notes: spinwait boot uses a hart lottery and shared stack/task arrays; both boot and secondary paths may attempt SBI FWFT shadow-stack enable and disable user CFI BCFI on failure.
