# Research: sources/bpf-next/drivers/comedi/drivers/das08_pci.c

Source group: `group-001204-03d213c133fd`
Grouped report: `Docs/researches/groups/group-001204-03d213c133fd_research.md`

## `sources/bpf-next/drivers/comedi/drivers/das08_pci.c`
- Purpose and integration: PCI-specific front-end for `pci-das08`, again using the shared DAS08 implementation.
- Important symbols/configuration: one board descriptor with 12-bit AI, bipolar-5 range table selection, 3 DI/4 DO, and 8254 at offset 4; `das08_pci_auto_attach()` enables PCI, uses BAR 2 (`pci_resource_start(pdev, 2)`), and then calls `das08_common_attach()`.
- Risks and study notes: probe logic is minimal because only one board is supported; BAR selection is fixed in code and must match the board layout.
