# Research: sources/bpf-next/arch/sh/kernel/stacktrace.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/stacktrace.c`
- Purpose: generic stack-trace capture helpers `save_stack_trace()` and `save_stack_trace_tsk()` using the active unwinder and optional scheduler-frame filtering.
- Integration: built on `unwind_stack()` and `stacktrace_ops`. Risk/study: task trace path uses `tsk->thread.sp` but passes `current` as the task argument to `unwind_stack()`, which is worth checking against unwinder expectations.
