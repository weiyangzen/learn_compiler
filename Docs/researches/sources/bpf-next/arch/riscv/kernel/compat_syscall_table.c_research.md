# Research: sources/bpf-next/arch/riscv/kernel/compat_syscall_table.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/compat_syscall_table.c`
- Purpose: builds the 32-bit compat syscall dispatch table and prototypes the compat syscall entry points.
- Important symbols: `compat_sys_call_table`, macro redefinitions around `__SYSCALL`, inclusion of `asm/syscall_table_32.h`.
- Dependencies: asm-generic syscall headers, RISC-V pt_regs-based syscall calling convention, compat syscall implementations.
- Integration role: provides indexed dispatch from compat syscall number to `__riscv_*` handlers.
- Risks: correctness depends on `syscall_table_32.h` entries matching the generated prototypes and table size `__NR_syscalls`.
- Study notes: all entries default to `__riscv_sys_ni_syscall` before the generated overrides.
