# Research: sources/bpf-next/arch/sh/drivers/pci/pci-sh7780.c

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/drivers/pci/pci-sh7780.c`
Purpose: low-level PCI host-controller init and error IRQ handling for SH7780/SH7785/SH7763 family. Key symbols: resource table, `sh7780_pci_controller`, error descriptor arrays, `sh7780_pci_err_irq()`, `sh7780_pci_serr_irq()`, `sh7780_pci_setup_irqs()`, `sh7780_pci66_init()`, `sh7780_pci_init()`. Dependencies/integration: uses generic common helpers, SH4 register defs, memory layout globals, and `register_pci_controller()`. Risks/study notes: resource windows are pruned in 29-bit mode for 32-bit-only memory apertures; init order matters because IRQs are live before final bus registration.
