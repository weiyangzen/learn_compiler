# Research: sources/bpf-next/arch/nios2/kernel/ptrace.c

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/kernel/ptrace.c`
Purpose: ptrace/regset implementation for Nios II. Important pieces are `genregs_get/set()`, `nios2_regsets`, `task_user_regset_view()`, syscall trace entry/exit hooks, and `arch_ptrace()` passthrough; it depends on `pt_regs` plus `switch_stack` for callee-saved registers. Integration role: debugger/core-dump register exposure; risk: general-regset layout must stay consistent with UAPI `PTR_*` numbering and signal/KGDB conventions.
