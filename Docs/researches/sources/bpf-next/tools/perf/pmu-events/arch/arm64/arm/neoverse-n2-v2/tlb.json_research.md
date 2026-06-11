# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/tlb.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/tlb.json`
Purpose: N2-v2 TLB/walk event set. It largely matches N1 but updates walk descriptions to explicitly include some translation faults and preload-triggered walks. Integration supports all visible TLB miss metrics; study note is that walk semantics are slightly broader than the older N1 wording.
