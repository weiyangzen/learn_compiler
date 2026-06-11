# Research: sources/bpf-next/drivers/irqchip/irq-mtk-sysirq.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-mtk-sysirq.c`
- Purpose: MediaTek sysirq polarity-inversion layer above a parent interrupt controller.
- Important symbols: `struct mtk_sysirq_chip_data`, `mtk_sysirq_set_type()`, domain alloc/translate ops, arrays `intpol_bases`, `intpol_idx`, `which_word`.
- Dependencies/integration: hierarchical OF-only domain; probe can map multiple INTPOL register windows and precomputes which base/word each hwirq belongs to for fast `set_type`.
- Risks: memory footprint scales with total INTPOL bits; only polarity inversion is implemented locally, while masking/EOI are parent passthrough; no bounds check in alloc beyond whatever parent or precomputed tables imply.
- Study notes: the precomputed lookup tables are the main implementation idea; child low/falling types are converted into high/rising parent types by polarity inversion.
