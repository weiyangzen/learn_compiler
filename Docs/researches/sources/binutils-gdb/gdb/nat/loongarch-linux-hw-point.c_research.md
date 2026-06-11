# Research: sources/binutils-gdb/gdb/nat/loongarch-linux-hw-point.c

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/loongarch-linux-hw-point.c`
- Purpose: Linux-specific bridge from LoongArch debug-reg state to per-LWP pending-change bits and ptrace `GETREGSET`/`SETREGSET` operations.
- Important symbols/configuration: `loongarch_dr_change_callback`, `loongarch_notify_debug_reg_change`, `loongarch_linux_set_debug_regs`, `loongarch_linux_get_debug_reg_capacity`.
- Dependencies/integration: depends on `linux-nat.h` LWP iteration/arch-private hooks, LoongArch regset note types `NT_LOONGARCH_HW_WATCH` and `NT_LOONGARCH_HW_BREAK`, and `struct loongarch_user_watch_state`.
- Risks/study notes: actual hardware-register writes are deferred until resume time; this keeps ptrace traffic down but means per-LWP pending-change bits must stay synchronized. Capacity reads clamp to compile-time maxima and warn on unexpected kernel reports.
