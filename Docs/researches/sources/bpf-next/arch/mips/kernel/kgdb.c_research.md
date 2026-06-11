# Research: sources/bpf-next/arch/mips/kernel/kgdb.c

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/kgdb.c`
Purpose: MIPS KGDB architecture support: register mapping, trap-to-signal translation, breakpoint emission, notifier hookup, and sleeping-thread register export.

Key symbols/configuration: `hard_trap_info[]`, `dbg_reg_def[]`, `dbg_set_reg()`, `dbg_get_reg()`, `arch_kgdb_breakpoint()`, `kgdb_mips_notify()`, `kgdb_arch_handle_exception()`, `arch_kgdb_ops`, `kgdb_arch_init()/exit()`.

Dependencies/integration: tied to `struct pt_regs`, current thread FPU state, die notifier infrastructure, `kgdb_handle_exception()`, and cache flush logic. Register definitions include GPRs, CP0 state, and FP register slots.

Risks/study notes: FP register access is conditional on `ST0_CU1`; unsupported/unowned FP state is silently skipped or zeroed. Breakpoint stepping adjusts EPC when KGDB itself inserted the break instruction.
