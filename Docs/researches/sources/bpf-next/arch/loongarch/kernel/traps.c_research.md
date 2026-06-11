# Research: sources/bpf-next/arch/loongarch/kernel/traps.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kernel/traps.c`
- Central exception/interrupt handling implementation for native LoongArch, including trap dispatch tables, register dumps, lazy FP/SIMD/LBT enable, vector setup, and exception-specific signal translation.
- `exception_table[]` maps hardware exception codes to handlers like `handle_tlb_load`, `handle_sys`, `handle_bp`, `handle_lsx`, etc.; `trap_init()` copies handlers into the exception vector area via `set_handler()`.
- Diagnostics are extensive: `show_stacktrace()`, `show_code()`, `__show_regs()`, and CSR pretty-printers decode `CRMD`, `PRMD`, `EUEN`, `ECFG`, `ESTAT`; `die()` coordinates notifier, oops, kexec, panic, and task death paths.
- Fault handlers implement architecture semantics: `do_ale()` optionally emulates unaligned access, `do_bp()` routes kgdb/kprobe/uprobe breakpoints and BUG traps, `do_bce()` synthesizes bounds info from decoded instructions, `do_fpe()` converts FCSR causes to `SIGFPE`, `do_fpu/do_lsx/do_lasx/do_lbt()` lazily claim auxiliary state.
- Risks/study notes: many handlers temporarily enable local IRQs depending on prior privilege state; correctness depends on matching CSR/exception encoding macros, unwind support, and helper routines like `fixup_exception()`, `emulate_load_store_insn()`, and `own_fpu_inatomic()`.
