# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/exception.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/exception.json`
Purpose: documented N1 exception taxonomy. It covers architecturally visible exceptions, local vs trapped variants, and gives unusually detailed descriptions of abort and FIQ/IRQ semantics. Integration is high-quality source metadata for perf exception reporting; risk is minimal beyond the fact that “taken locally” vs “not taken locally” is essential to interpret paired counters.
