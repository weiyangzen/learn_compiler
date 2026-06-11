# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/memory.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/memory.json`
Purpose: N2-v2 memory traffic file with alignment and MTE visibility. Beyond N1’s access/error/remote events, it adds `LDST_ALIGN_LAT`, `LD_ALIGN_LAT`, `ST_ALIGN_LAT`, and `MEM_ACCESS_CHECKED{,_RD,_WR}`. Integration broadens memory diagnostics and MTE observability; study note is that several counters are phrased as “in a cycle,” signaling count-model nuances.
