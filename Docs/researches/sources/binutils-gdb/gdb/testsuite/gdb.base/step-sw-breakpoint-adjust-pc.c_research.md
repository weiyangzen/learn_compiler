# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/step-sw-breakpoint-adjust-pc.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-sw-breakpoint-adjust-pc.c`
Purpose: software-breakpoint PC-adjustment test. Macro `INSN` emits `nop`; `test_user_bp()` and `test_step_resume()` place same-sized instructions around marked breakpoint sites, with `foo()` as a call target. Study note: the exact instruction size relative to `decr_pc_after_break` is the crux, so this is architecture-sensitive.
