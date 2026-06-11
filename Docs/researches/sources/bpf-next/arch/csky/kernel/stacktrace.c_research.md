# Research: sources/bpf-next/arch/csky/kernel/stacktrace.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/stacktrace.c`
Implements stack walking, `show_stack`, `__get_wchan`, and `save_stack_trace*`, with separate frame-pointer and non-frame-pointer modes. It resolves ftrace graph return addresses and handles blocked tasks via saved switch-stack state. Integration is debug, scheduler, perf, and lockdep-style diagnostics; risk is partial accuracy in the non-frame-pointer fallback.
