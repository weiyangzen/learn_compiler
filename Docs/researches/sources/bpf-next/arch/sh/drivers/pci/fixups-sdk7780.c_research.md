# Research: sources/bpf-next/arch/sh/drivers/pci/fixups-sdk7780.c

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/drivers/pci/fixups-sdk7780.c`
Purpose: IRQ routing table for SDK7780SE03. Key symbols: four `sdk7780_irq_tab` rows indexed by `pin-1` and `slot`, `pcibios_map_platform_irq()`. Risks/study notes: the mapping uses direct array indexing with no guard, so caller validity matters.
