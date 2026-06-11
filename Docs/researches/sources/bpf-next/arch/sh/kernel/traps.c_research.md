# Research: sources/bpf-next/arch/sh/kernel/traps.c

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/kernel/traps.c`
- Purpose: common SH fatal-trap/oops path plus generic trap handlers for debug, BUG, and NMI vectors.
- Important symbols: `die()` serializes oops reporting with `die_lock`, prints regs/modules/stack, taints kernel, optionally `crash_kexec()`/`panic()`, then kills the task; `die_if_kernel()` and `die_if_no_fixup()` gate fatal handling on `user_mode()` and exception-table fixups.
- Dependencies/integration: relies on `search_exception_tables()`, notifier chain `notify_die()`, SH trap macros like `BUILD_TRAP_HANDLER`, `instruction_size()`, and unwinder state via `unwinder_faulted`.
- Risks/study notes: BUG handling rewinds `pc` and inspects instruction memory directly; unwind fallback is triggered by `BUGFLAG_UNWINDER`; NMI path deliberately tolerates unhandled NMIs with a warning instead of always panicking.
