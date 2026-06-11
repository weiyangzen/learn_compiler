# Research: sources/bpf-next/arch/sh/drivers/pci/fixups-rts7751r2d.c

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/drivers/pci/fixups-rts7751r2d.c`
Purpose: IRQ routing and PCIC register setup for RTS7751R2D/LBOXRE2 boards. Key symbols: `rts7751r2d_irq_tab`, `lboxre2_irq_tab`, `pcibios_map_platform_irq()`, `pci_fixup_pcic()`. Dependencies/integration: switches routing by `mach_is_lboxre2()`, then programs SH7751 PCIC local/interrupt registers. Risks/study notes: slot index is used directly into fixed arrays with no visible bounds check.
