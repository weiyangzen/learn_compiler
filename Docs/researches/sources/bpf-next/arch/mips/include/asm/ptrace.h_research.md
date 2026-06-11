# Research: sources/bpf-next/arch/mips/include/asm/ptrace.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/ptrace.h`
- Purpose: architectural trap-frame definition and ptrace/register access helpers.
- Key symbols: `struct pt_regs`, `regs_get_register()`, `regs_within_kernel_stack()`, `regs_get_kernel_stack_nth()`, `user_mode()`, `regs_return_value()`, `current_pt_regs()`, and ptrace externs for GPR/FPR/watch regs.
- Dependencies/integration/risk: depends on `uapi/asm/ptrace.h`, thread stack layout, and exception entry conventions. Risk is offset/layout stability: the file calls out that additions must also update `regoffset_table[]` in `arch/mips/kernel/ptrace.c`.
