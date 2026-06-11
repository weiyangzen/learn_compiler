# Research: sources/bpf-next/arch/arc/kernel/perf_event.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/perf_event.c`
This is a substantial ARC PMU driver for perf, mapping generic/cache/raw perf events onto ARC PCT hardware conditions discovered at probe time from counter-condition name registers. It implements event init/add/del/start/stop/read, overflow interrupt handling on ARCv2, sysfs event/format exposure, and callchain collection via ARC unwind for kernel stacks. Dependencies span aux registers, perf core, OF platform probing, and stack unwinding. Risks: the hardware event-name mapping is dynamic and fragile, overflow support is ISA-dependent, and counter semantics differ by core generation.
