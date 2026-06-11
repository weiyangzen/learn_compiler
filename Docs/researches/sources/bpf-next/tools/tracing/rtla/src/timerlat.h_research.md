# Research: sources/bpf-next/tools/tracing/rtla/src/timerlat.h

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/tracing/rtla/src/timerlat.h`
- Purpose: timerlat-specific public types and function declarations.
- Important symbols/config: `enum timerlat_tracing_mode`, `struct timerlat_params` extending `common_params` with timer period, stack printing, DMA latency, idle-state, BPF action program, and stack format.
- Dependencies/integration: included by timerlat, BPF, and auto-analysis code paths.
- Risks/study notes: comments define three tracing modes, but visible implementation details are split across multiple files, so behavior should be followed through call sites rather than inferred from the enum alone.
