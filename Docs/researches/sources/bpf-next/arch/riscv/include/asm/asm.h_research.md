# Research: sources/bpf-next/arch/riscv/include/asm/asm.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/asm.h`
Core RISC-V assembly utility header defining width-dependent mnemonics (`REG_L`, `REG_S`, `RISCV_PTR`, `SZREG`), per-CPU address macros, GP loading, register save/restore blocks, and kprobe blacklist emission. Integration is architecture-wide; risks are xlen/pointer-size assumptions and heavy dependence on generated offsets like `PT_*` and `TASK_TI_CPU_NUM`.
