# Research: sources/bpf-next/tools/perf/trace/beauty/tracepoints/x86_irq_vectors.c

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/tracepoints/x86_irq_vectors.c`
x86 tracepoint beautifier for IRQ vector numbers, using a generated `_VECTOR` suffix array for both formatting and reverse lookup (`strtoul`). It is architecture-specific and integrates through the shared `strarray` helpers; correctness is tied to the generated vector table.
