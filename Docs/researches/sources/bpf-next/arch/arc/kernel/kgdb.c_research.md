# Research: sources/bpf-next/arch/arc/kernel/kgdb.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/kgdb.c`
ARC kgdb support translates between kernel `pt_regs`/`callee_regs` and GDB register arrays, manages software breakpoints, and emulates single-step by planting temporary traps at next-PC and branch target addresses using `disasm_next_pc()`. Key entrypoints are `pt_regs_to_gdb_regs()`, `gdb_regs_to_pt_regs()`, `kgdb_arch_handle_exception()`, and `kgdb_trap()`. It depends on the disassembler, cache flush support, and current task saved callee regs. Risk: single-step logic is inherently delicate around delay slots and branch targets, and the global `single_step_data` is a notable shared state point.
