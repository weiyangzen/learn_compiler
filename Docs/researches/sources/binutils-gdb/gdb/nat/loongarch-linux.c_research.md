# Research: sources/binutils-gdb/gdb/nat/loongarch-linux.c

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/loongarch-linux.c`
- Purpose: per-thread lifecycle hooks for LoongArch Linux native debugging, mainly pushing deferred debug-register updates at resume time.
- Important symbols/configuration: `loongarch_linux_prepare_to_resume`, `loongarch_linux_new_thread`, `loongarch_linux_delete_thread`.
- Dependencies/integration: uses `arch_lwp_info` change bitmaps plus process-wide state from `loongarch_get_debug_reg_state`; writes hardware registers through `loongarch_linux_set_debug_regs`.
- Risks/study notes: new threads inherit process-wide hardware breakpoint/watchpoint state by marking all relevant slots changed. If arch-private state is missing, resume does nothing, which is correct only before any watchpoint state exists.
