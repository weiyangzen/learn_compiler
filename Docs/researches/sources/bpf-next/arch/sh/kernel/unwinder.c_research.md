# Research: sources/bpf-next/arch/sh/kernel/unwinder.c

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/kernel/unwinder.c`
- Purpose: runtime arbitration among registered SH stack unwinders.
- Important symbols: built-in fallback unwinder `stack_reader`; `unwinder_register()` inserts unwinders by rating; `unwind_stack()` downgrades to a lower-rated unwinder if `unwinder_faulted` was set.
- Dependencies/integration: depends on `struct unwinder`/`stacktrace_ops` ABI from `asm/unwinder.h`; `traps.c` sets `unwinder_faulted` on BUGs marked with `BUGFLAG_UNWINDER`.
- Risks/study notes: `select_unwinder()` returns `NULL` if best equals `curr_unwinder`, but `unwinder_register()` assigns that result directly, so the visible code suggests a possible `curr_unwinder = NULL` bug on no-op registrations.
