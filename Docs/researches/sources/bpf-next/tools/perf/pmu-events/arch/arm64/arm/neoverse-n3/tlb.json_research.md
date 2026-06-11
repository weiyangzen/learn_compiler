# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/tlb.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/tlb.json`
Purpose: N3 TLB file with the deepest visible translation-walk breakdown. Beyond standard access/refill/walk counters, it adds per-cycle walk occupancy, hardware update/step counts, and large-vs-small page walk classification for both DTLB and ITLB. Integration supports detailed page-size and walk-cost analysis; study note is that several counters explicitly include faulting walks except where page size would be undefined.
