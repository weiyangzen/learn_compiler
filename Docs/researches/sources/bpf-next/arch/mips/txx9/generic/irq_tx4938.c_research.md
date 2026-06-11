# Research: sources/bpf-next/arch/mips/txx9/generic/irq_tx4938.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/txx9/generic/irq_tx4938.c`
- Purpose/integration: TX4938 analogue of the TX4927 IRQ init file.
- Key symbols/deps: same structure as TX4927 but using `TX4938_*` constants and counts.
- Study notes: mostly parallel code; differences are SoC constant sets rather than logic.
