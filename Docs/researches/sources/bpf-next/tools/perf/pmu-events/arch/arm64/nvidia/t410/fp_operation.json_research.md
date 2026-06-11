# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/fp_operation.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/fp_operation.json`
Defines T410 floating-point operation classes entirely through `ArchStdEvent` names: precision families, scalable vs fixed op counts, and minimum-type counters for SP/HP/BF16/FP8. It is designed for arithmetic-intensity and precision-mix metrics rather than raw instruction counting. Risk: nearly every counter is operation-weighted, so users must not equate these with instruction totals.
