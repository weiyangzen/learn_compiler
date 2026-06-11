# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/retired.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/retired.json`
Purpose: N3 retired-event file with detailed branch retirement breakdown. New important symbols include `PC_WRITE_RETIRED`, direct/indirect/return retired counts, taken-only counts, and correctly/mispredicted retired subtypes such as `BR_RETURN_MIS_PRED_RETIRED`. Integration enables much finer branch-effectiveness metrics than N1/N2/V1; study note is that this file is the retired-side counterpart to the simpler speculative branch files.
