# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/tlb.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/tlb.json`
Purpose: N1 TLB and translation-walk event set. It covers L1/L2 instruction/data TLB accesses and refills, walk counts, and read/write splits, with detailed exclusions around faults, AT instructions, maintenance, and hardware prefetch. Integration supports TLB miss ratios and MPKIs; study note is that walk counts may include partial translations and preload-triggered walks.
