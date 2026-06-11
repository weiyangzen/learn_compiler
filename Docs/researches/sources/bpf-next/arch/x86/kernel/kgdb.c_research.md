# Research: sources/bpf-next/arch/x86/kernel/kgdb.c

Source group: `group-000930-b41cee96495a`
Grouped report: `Docs/researches/groups/group-000930-b41cee96495a_research.md`

## `sources/bpf-next/arch/x86/kernel/kgdb.c`
- Purpose: x86 KGDB architecture backend, including register mapping, breakpoint management, exception handling, and NMI-based CPU roundup.
- Key symbols/config: `dbg_reg_def[]`, `dbg_set_reg()`, `dbg_get_reg()`, `sleeping_thread_to_gdb_regs()`, hardware-breakpoint state `breakinfo[]`, `kgdb_arch_handle_exception()`, notifier/NMI registration in `kgdb_arch_init()`, breakpoint insertion/removal in `kgdb_arch_set_breakpoint()`/`kgdb_arch_remove_breakpoint()`, and `arch_kgdb_ops`.
- Dependencies/integration: tied to perf hw breakpoints, debug registers, die notifiers, NMI handlers, `text_poke_kgdb()`, and generic KGDB state such as `kgdb_active`, `kgdb_cpu_doing_single_step`, `kgdb_handle_exception()`.
- Risks/study notes: early-debug path programs DR registers directly; text patching is refused if `text_mutex` is held; stepping from kernel to user space is force-resumed; some loops hardcode `4` instead of `HBP_NUM`, worth checking against breakpoint count assumptions.
