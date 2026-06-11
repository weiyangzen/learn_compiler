# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/memory.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/memory.json`
Defines generic T410 memory-access, memory-error, remote-access, alignment-latency, and outstanding-access-per-cycle events. It is the main source for latency-style derived metrics such as load-average latency and instruction-fetch average latency. Risk: per-cycle occupancy counters (`*_PERCYC`) are not direct latency timestamps; they only support averaged inference.
