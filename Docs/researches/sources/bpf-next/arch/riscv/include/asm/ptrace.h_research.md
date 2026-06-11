# Research: sources/bpf-next/arch/riscv/include/asm/ptrace.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/ptrace.h`
Kernel trap-frame layout and register accessor helpers. `struct pt_regs` stores GPRs, status/badaddr/cause, and `orig_a0`; helpers expose instruction pointer, stack/frame pointer, return value, kernel arguments, IRQ state, and generic register lookup by offset. This file underpins syscall entry, tracing, unwinding, and ftrace preparation; risk is ABI sensitivity because `user_regs_struct` must remain a prefix-compatible userspace view.
