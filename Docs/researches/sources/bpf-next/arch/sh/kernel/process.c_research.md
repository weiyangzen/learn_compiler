# Research: sources/bpf-next/arch/sh/kernel/process.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/process.c`
- Purpose: architecture-specific task-struct duplication and extended-state lifetime management; copies lazy FPU state on fork, frees xstate on task release, and sizes the xstate cache based on hardware/soft FPU support.
- Integration: shared between process creation and FPU context-management code. Risk/study: `task_xstate_cachep` remains `NULL` when `xstate_size` is zero, so callers must respect the no-FPU path.
