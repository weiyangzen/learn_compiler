# Research: sources/bpf-next/kernel/stacktrace.c

Source group: `group-003937-694e773e6866`
Grouped report: `Docs/researches/groups/group-003937-694e773e6866_research.md`

## `sources/bpf-next/kernel/stacktrace.c`
- Purpose: common stack-trace formatting and capture helpers, with either `CONFIG_ARCH_STACKWALK` callbacks or older weak fallback APIs.
- Important symbols: `stack_trace_print()`, `stack_trace_snprint()`, `stack_trace_save*()` variants, `stack_trace_save_tsk_reliable()`, `stack_trace_save_user()`, `filter_irq_stacks()`.
- Dependencies/config: depends on arch-provided walkers like `arch_stack_walk()` / `arch_stack_walk_reliable()` / `arch_stack_walk_user()` when enabled; otherwise uses weak `save_stack_trace_*` hooks.
- Integration role: uniform exported API for diagnostics, proc/debug users, reliability-sensitive consumers, and IRQ-stack filtering.
- Risks: task stack capture requires `try_get_task_stack()`; reliable traces only exist under `CONFIG_HAVE_RELIABLE_STACKTRACE`; fallback weak implementations only warn and may provide poor coverage.
- Study notes: `skipnr + 1` in current-task capture intentionally drops the helper frame; `filter_irq_stacks()` trims after the first IRQ/softirq entry text symbol range.
