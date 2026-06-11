# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a78/pipeline.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a78/pipeline.json`
Purpose: A78 pipeline file with topdown-relevant stall refinement. Besides `STALL_FRONTEND`/`STALL_BACKEND`, it adds `STALL`, slot counters (`STALL_SLOT_BACKEND`, `STALL_SLOT_FRONTEND`, `STALL_SLOT`), and `STALL_BACKEND_MEM`. Integration is stronger support for pipeline-efficiency metrics; study note is that cycle counters and slot counters must not be mixed without normalization.
