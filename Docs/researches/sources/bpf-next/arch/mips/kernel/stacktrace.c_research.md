# Research: sources/bpf-next/arch/mips/kernel/stacktrace.c

Source group: `group-000789-40a9e770d821`
Grouped report: `Docs/researches/groups/group-000789-40a9e770d821_research.md`

## `sources/bpf-next/arch/mips/kernel/stacktrace.c`
- Purpose: save kernel stack traces for current or arbitrary tasks using either raw stack scanning or MIPS unwind helpers.
- Important symbols: `save_raw_context_stack()`, `save_context_stack()`, `save_stack_trace()`, and `save_stack_trace_tsk()`.
- Configuration behavior: with `CONFIG_KALLSYMS`, unwind-based tracing uses `unwind_stack()` and respects `raw_show_trace`; otherwise it falls back to raw stack scanning for kernel text addresses.
- Dependencies/integration: relies on task stack layout (`task_stack_page`, `THREAD_SIZE`), scheduler symbol filtering via `in_sched_functions()`, and `prepare_frametrace()` for current task snapshots.
- Risks: raw scan mode may include false positives from values that merely look like kernel text addresses; non-current task tracing depends on saved `reg29/reg31` thread state.
- Study notes: pairs conceptually with the richer register/backtrace dumping in `traps.c`, but this file is the reusable stacktrace API surface.
