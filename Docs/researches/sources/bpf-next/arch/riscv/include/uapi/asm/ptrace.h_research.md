# Research: sources/bpf-next/arch/riscv/include/uapi/asm/ptrace.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/uapi/asm/ptrace.h`
Userspace ptrace/core-dump ABI. It defines `user_regs_struct`, FP/vector state layouts, extensible context headers, maximum vector length, and user-CFI ptrace state bits/structures. Integration role is debugger, signal-frame, and core-dump ABI; risk/study point is the extensible sigcontext design, especially for vector and CFI state.
