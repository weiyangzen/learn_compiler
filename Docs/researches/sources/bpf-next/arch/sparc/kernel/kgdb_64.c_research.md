# Research: sources/bpf-next/arch/sparc/kernel/kgdb_64.c

Source group: `group-000889-2b494475b17c`
Grouped report: `Docs/researches/groups/group-000889-2b494475b17c_research.md`

## `sources/bpf-next/arch/sparc/kernel/kgdb_64.c`
Purpose: SPARC64 KGDB arch glue for register translation, trap entry, and resume semantics. Key symbols are `pt_regs_to_gdb_regs()`, `sleeping_thread_to_gdb_regs()`, `gdb_regs_to_pt_regs()`, `kgdb_trap()`, and `arch_kgdb_ops` with the `ta 0x72` breakpoint encoding. It depends on SPARC register-window layout (`struct reg_window`, `STACK_BIAS`), trap state fields (`tpc`, `tnpc`, `tstate`, `y`), and generic KGDB helpers like `kgdb_handle_exception()`. Integration role: converts live/sleeping task state into GDB’s register file, handles continue/detach/kill packets, and ensures PC/NPC advance past the synthetic breakpoint. Risk/study note: `gdb_regs_to_pt_regs()` preserves `TSTATE_CWP` even if GDB changes `GDB_STATE`; that is a critical SPARC window-safety rule.
