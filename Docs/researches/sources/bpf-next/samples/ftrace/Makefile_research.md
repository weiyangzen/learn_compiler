# Research: sources/bpf-next/samples/ftrace/Makefile

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/ftrace/Makefile`
- Purpose: builds multiple ftrace direct-call, multi-target, ops, and trace-array samples.
- Key config: `CONFIG_SAMPLE_FTRACE_DIRECT*`, `CONFIG_SAMPLE_FTRACE_OPS`, and `CONFIG_SAMPLE_TRACE_ARRAY` gate object selection; `CFLAGS_sample-trace-array.o := -I$(src)` ensures the local trace header is found.
- Integration: ties together architecture-specific direct-trampoline demos and trace-array instance usage.
