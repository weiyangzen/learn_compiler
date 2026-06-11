# Research: sources/bpf-next/arch/mips/generic/irq.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/generic/irq.c`
Purpose: generic helpers mapping CP0 interrupt sources to Linux IRQ numbers. Key symbols: `get_c0_fdc_int()`, `get_c0_perfcount_int()`, `get_c0_compare_int()`. Dependencies/integration: chooses between GIC-provided mappings, plain CPU IRQ base offsets, or `panic("Unimplemented!")` for VEIC in some cases; used by generic timer/perf/FDC users. Risks/study: VEIC paths for FDC/perf are explicitly not implemented.
