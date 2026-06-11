# Research: sources/bpf-next/arch/hexagon/kernel/stacktrace.c

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/stacktrace.c`
Purpose: simple frame-pointer-based stack trace capture. Key items: `save_stack_trace()` walks `struct stackframe { fp, rets; }` within current task stack bounds, honoring `trace->skip`. Dependencies/integration: used by stacktrace consumers when enabled. Risks/study: requires reliable frame pointers and only traces current task.
