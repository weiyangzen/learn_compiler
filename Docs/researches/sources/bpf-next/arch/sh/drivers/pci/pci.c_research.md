# Research: sources/bpf-next/arch/sh/drivers/pci/pci.c

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/drivers/pci/pci.c`
Purpose: SH architecture PCI core: controller registration, root-bus scanning, resource alignment, error-status reporting, and I/O-port mapping. Key symbols: controller list (`hose_head`), `register_pci_controller()`, `pcibios_scanbus()`, `pci_config_lock`, `pcibios_init()`, `pcibios_report_status()`, `__pci_ioport_map()`. Dependencies/integration: bridges SH `pci_channel` objects into generic PCI host bridges. Risks/study notes: `register_pci_controller()` requests global resources before scan and only shallowly unwinds on conflict; multi-domain safety depends on correct `io_map_base` setup.
