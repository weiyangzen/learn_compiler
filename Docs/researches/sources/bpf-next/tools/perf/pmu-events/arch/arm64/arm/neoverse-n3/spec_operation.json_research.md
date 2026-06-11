# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/spec_operation.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/spec_operation.json`
Purpose: N3 speculative operation taxonomy. Compared with N2-v2, it drops some older unaligned/branch-subtype entries in the visible chunk and adds compare-and-swap locality counters `CAS_NEAR_PASS`, `CAS_NEAR_SPEC`, and `CAS_FAR_SPEC`. Integration supports operation-mix plus atomic locality analysis; study note is that the visible set is less branch-granular here because retired.json carries more control-flow detail.
