# Research: sources/bpf-next/arch/mips/pci/pci-ar71xx.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/pci-ar71xx.c`
- Purpose: AR71xx PCI host controller driver with custom config-cycle registers and chained interrupt fanout.
- Key symbols/config: `ar71xx_pci_controller` owns config base, top-level IRQ, resource windows, and derived IRQ base. `ar71xx_pci_set_cfgaddr()` programs command/address registers with byte-lane-enable bits from `ar71xx_pci_ble_table`. `ar71xx_pci_check_error()` clears/optionally logs PCI and AHB bus errors.
- Dependencies/integration: depends on ATH79 reset/DDR helpers, platform resources, and the generic MIPS `pci_controller`.
- Risks/study notes: local vs bus config accesses differ in byte-lane placement. Interrupt delivery is split across `DEV0/1/2` and `CORE` bits and then remapped onto `ATH79_PCI_IRQ_BASE`.
