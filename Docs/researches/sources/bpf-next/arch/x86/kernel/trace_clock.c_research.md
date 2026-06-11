# Research: sources/bpf-next/arch/x86/kernel/trace_clock.c

Source group: `group-000932-e2e6afcdab61`
Grouped report: `Docs/researches/groups/group-000932-e2e6afcdab61_research.md`

## `sources/bpf-next/arch/x86/kernel/trace_clock.c`
- Purpose: exposes a raw x86 trace clock based directly on the ordered TSC.
- Important symbols/config: `trace_clock_x86_tsc()`.
- Dependencies: `rdtsc_ordered()`, trace clock API.
- Integration role: optional high-resolution tracing clock source for x86 that returns cycle counts rather than nanoseconds.
- Risks/study notes: callers must understand it is not time-normalized; ordering is provided by `rdtsc_ordered()` rather than plain `RDTSC`.
