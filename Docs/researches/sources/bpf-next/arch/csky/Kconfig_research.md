# Research: sources/bpf-next/arch/csky/Kconfig

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/Kconfig`
- Purpose: primary C-SKY architecture Kconfig, defining architecture capabilities, CPU model selection, MMU/cache/PMU/FPU/highmem/SMP features, and build-time defaults.
- Key symbols/config: `config CSKY`, CPU choice (`CPU_CK610/807/810/860`), `PAGE_OFFSET`, `CPU_ASID_BITS`, `HIGHMEM`, `SMP`, `HAVE_TCM`, feature selects for tracing, kprobes, perf, DMA, PCI.
- Dependencies/integration: drives nearly every conditional path in `arch/csky`; ABI-v1/v2 behavior, cache/MMU code, and assembly save layouts all depend on these options.
- Risks: many selects encode architectural assumptions; mismatched CPU feature combinations can silently miscompile low-level code.
- Study notes: this is the architecture contract. Read it before interpreting csky source paths.
