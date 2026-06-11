# Research: sources/bpf-next/arch/riscv/include/asm/suspend.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/suspend.h`
Suspend/hibernate CPU-context ABI. `struct suspend_context` stores `pt_regs` plus CSR/MMU state, and the header declares low-level suspend/resume, CSR save/restore, hibernation save/restore, SBI suspend helpers, and `in_suspend`. Integration role is CPU PM and hibernation assembly/C coordination; risk is strict layout dependence for resume code.
