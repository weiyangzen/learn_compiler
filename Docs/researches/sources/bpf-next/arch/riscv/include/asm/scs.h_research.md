# Research: sources/bpf-next/arch/riscv/include/asm/scs.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/scs.h`
Assembler-only shadow call stack support macros. Under `CONFIG_SHADOW_CALL_STACK` it loads/saves SCS pointers in `gp` for init, IRQ, and current task contexts; otherwise macros expand to nothing. Integration role is trap/entry assembly support; study note is that SCS state is threaded through `thread_info.scs_sp`.
