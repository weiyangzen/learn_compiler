# Research: sources/bpf-next/tools/perf/trace/beauty/tracepoints/x86_irq_vectors.sh

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/tracepoints/x86_irq_vectors.sh`
Generates the x86 IRQ vector name table from `irq_vectors.h`, first resolving `FIRST_EXTERNAL_VECTOR` to its numeric constant so downstream entries become directly indexable. The script is narrowly tailored to current header patterns and performs simple textual substitution rather than preprocessing.
