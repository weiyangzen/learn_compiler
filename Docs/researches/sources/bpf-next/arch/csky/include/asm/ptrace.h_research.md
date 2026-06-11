# Research: sources/bpf-next/arch/csky/include/asm/ptrace.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/asm/ptrace.h`
Provides in-kernel helpers over the UAPI `struct pt_regs`: user/kernel mode checks, syscall/trap inspection, register accessors, and stack/frame helpers. Key pieces are `PS_S`, `USR_BKPT`, `current_pt_regs()`, `trap_no`, `in_syscall`, `regs_return_value`, `regs_get_register`, and `MAX_REG_OFFSET` with ABI-v1/v2 split. It is consumed by traps, ptrace, signals, perf, and probes; the notable risk is tight dependence on the exact `pt_regs` layout and trap encoding in `sr`.
