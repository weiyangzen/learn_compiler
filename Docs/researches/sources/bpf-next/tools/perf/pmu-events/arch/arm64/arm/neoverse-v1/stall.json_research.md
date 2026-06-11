# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/stall.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/stall.json`
Purpose: V1 stall/topdown support file. It includes coarse cycle stalls, slot stalls, total stall, and `STALL_BACKEND_MEM`, but not N3’s fine-grained subtype decomposition. Integration supports the V1 topdown formulas in `metrics.json`; risk is that the file exposes slot counters without declaring slot width locally.
