# Research: sources/bpf-next/arch/hexagon/kernel/traps.c

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/traps.c`
Purpose: main trap/exception/syscall dispatch and oops handling. Key items: maps VM causes to names, implements `show_stack`/`die`/`die_if_kernel`, fault-type helpers for misalignment/illegal/bus/cache errors, `do_genex()` cause dispatch, `do_trap0()` syscall and debug-trap handling, `do_machcheck()` stop, and `do_debug_exception()` rewriting the cause to `TRAP_DEBUG`. Dependencies/integration: central hub for `vm_entry.S`, syscall table, ptrace, KGDB, and fault handlers. Risks/study: syscall dispatch re-enables interrupts explicitly; unknown causes panic; debug-user and debug-kernel paths diverge sharply.
