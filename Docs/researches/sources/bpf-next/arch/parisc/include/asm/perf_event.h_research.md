# Research: sources/bpf-next/arch/parisc/include/asm/perf_event.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/perf_event.h`
Minimal perf-event helper that seeds a synthetic caller register frame from an IP and current stack pointer. Integration is with generic perf callchain capture; only a subset of machine state is represented.
