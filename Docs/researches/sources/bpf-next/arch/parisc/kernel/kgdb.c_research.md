# Research: sources/bpf-next/arch/parisc/kernel/kgdb.c

Source group: `group-000803-713d0744f79e`
Grouped report: `Docs/researches/groups/group-000803-713d0744f79e_research.md`

## `sources/bpf-next/arch/parisc/kernel/kgdb.c`
- Purpose: KGDB architecture support for PA-RISC, including trap notifier wiring, register marshaling, breakpoint patching, and single-step/continue handling.
- Important symbols/config: `arch_kgdb_ops.gdb_bpt_instr` is the breakpoint opcode; `kgdb_notifier` hooks die events; `pt_regs_to_gdb_regs()` / `gdb_regs_to_pt_regs()` translate between `pt_regs` and `struct parisc_gdb_regs`; `kgdb_arch_handle_exception()` handles `c`, `D`, `k`, and `s` packets, updates `iaoq`, PSW single-step bits, and uses `mtctl(...,0)` for stepping control.
- Dependencies: relies on PA-RISC trap encoding (`regs->iir`, `PARISC_KGDB_COMPILED_BREAK_INSN`), text patching (`__patch_text`), nofault reads, and generic KGDB notifier flow.
- Integration role: lets GDB stop kernel execution at breakpoints, inspect/modify full PA-RISC register state, and resume or single-step accurately through the PA instruction queue.
- Risks/study notes: the instruction queue (`iaoq[0]/[1]`) must be advanced manually after software break traps; notifier path disables local IRQs around KGDB handling; breakpoint insert/remove patch kernel text directly and assumes instruction-sized aligned access.
