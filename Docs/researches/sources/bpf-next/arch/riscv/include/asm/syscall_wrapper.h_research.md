# Research: sources/bpf-next/arch/riscv/include/asm/syscall_wrapper.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/syscall_wrapper.h`
RISC-V syscall wrapper macros around generic `SYSCALL_DEFINE*` expansion. It maps `pt_regs` argument registers to C parameters, handles 32-bit aliasing quirks for wide args, defines compat wrappers, and exposes weak conditional syscall stubs. Integration role is syscall implementation ABI glue; study point is the RV32 alias trick to preserve register argument ordering for >word-size parameters.
