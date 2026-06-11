# Research: sources/bpf-next/arch/powerpc/kernel/kgdb.c

Source group: `group-000821-d521aeff663a`
Grouped report: `Docs/researches/groups/group-000821-d521aeff663a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/kgdb.c`
Purpose: PowerPC KGDB backend: trap-to-signal mapping, register marshaling for GDB, breakpoint patching, and debugger hook installation.

Important symbols/configuration: `hard_trap_info[]` maps PowerPC trap vectors to GDB signal numbers; `sleeping_thread_to_gdb_regs()`, `dbg_get_reg()`, and `dbg_set_reg()` translate between `pt_regs`/thread state and GDB register layout; `kgdb_arch_handle_exception()` handles `s`/`c` packets and sets MSR single-step state (`MSR_DE`/`MSR_SE`); `kgdb_arch_set_breakpoint()` / `kgdb_arch_remove_breakpoint()` use instruction patching with `BREAK_INSTR`.

Dependencies/integration: depends on generic KGDB core, PowerPC debug hooks like `__debugger*`, `pt_regs`, optional SPE state on 85xx, and text patching helpers.

Risks: debugger hook installation swaps global handler pointers, so partial init/exit failures would be sensitive; register layout is ABI- and config-dependent; breakpoint handling intentionally ignores user-mode hits.

Study notes: trap mapping and reg packing are the most reusable parts; the hook replacement in `kgdb_arch_init()` shows where KGDB intercepts existing PowerPC debug entry points.
