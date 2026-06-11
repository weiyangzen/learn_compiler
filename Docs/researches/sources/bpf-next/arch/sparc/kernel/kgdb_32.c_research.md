# Research: sources/bpf-next/arch/sparc/kernel/kgdb_32.c

Source group: `group-000888-b06865d45377`
Grouped report: `Docs/researches/groups/group-000888-b06865d45377_research.md`

## `sources/bpf-next/arch/sparc/kernel/kgdb_32.c`
Purpose: KGDB architecture support for 32-bit SPARC register translation and trap handling. Important symbols: `pt_regs_to_gdb_regs()`, `sleeping_thread_to_gdb_regs()`, `gdb_regs_to_pt_regs()`, `kgdb_arch_handle_exception()`, `kgdb_trap()`, `arch_kgdb_ops`. Dependencies: `pt_regs`, `reg_window32`, trap table symbol `trapbase`, generic KGDB core, `flushw_all()`. Integration role: converts live or sleeping SPARC register/window state into GDB’s register file, handles continue/detach packets, and routes kernel breakpoint traps into KGDB. Risks/study notes: PSR writes preserve `CWP` explicitly to avoid register-window corruption; `kgdb_trap()` punts user-mode traps to normal interrupt handling instead of debugging them.
