# Research: sources/bpf-next/arch/sh/drivers/pci/common.c

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/drivers/pci/common.c`
Purpose: common helpers for early PCI config access, 66MHz capability probing, and delayed re-enable timers for PCI error IRQs. Key symbols: `fake_pci_dev()`, `EARLY_PCI_OP` accessors, `pci_is_66mhz_capable()`, `pcibios_enable_timers()`, `pcibios_handle_status_errors()`. Dependencies/integration: used by host-controller init code before full `pci_dev` structures exist. Risks/study notes: fake device/bus objects are static and reused, so only safe in the narrow early-init context shown.
