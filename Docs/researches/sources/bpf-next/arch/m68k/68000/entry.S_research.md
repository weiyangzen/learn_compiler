# Research: sources/bpf-next/arch/m68k/68000/entry.S

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/68000/entry.S`
- Purpose: core 68000 non-MMU exception, syscall, interrupt, and context-switch entry code.
- Important symbols: `system_call`, `ret_from_exception`, `resume`, `bad_interrupt`, `inthandler1`..`inthandler7`, generic `inthandler`, and `getthreadinfo` macro. Syscall tracing is handled in `do_trace`; invalid syscalls return `-ENOSYS`.
- Dependencies: uses ABI/frame offsets from `<asm/asm-offsets.h>` and `<asm/entry.h>`, thread flags from `thread_info`, and external C helpers such as `set_esp0`, `syscall_trace_enter/leave`, `do_notify_resume`, and `process_int`.
- Integration role: wired into vector tables by `ints.c` and `romvec.S`; `resume` is the low-level task switch path storing/restoring `THREAD_SR`, `THREAD_KSP`, and `THREAD_USP`.
- Risks/study notes: interrupt handlers are largely duplicated per autovector level, passing fixed vector numbers 65..71 into `process_int()`. Correctness depends on exact `PT_OFF_*`/`THREAD_*` offsets and save/restore macros; any struct layout drift is ABI-critical.
