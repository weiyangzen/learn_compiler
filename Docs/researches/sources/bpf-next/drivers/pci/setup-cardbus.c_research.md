# Research: sources/bpf-next/drivers/pci/setup-cardbus.c

Source group: `group-002964-3ab0c1be9f54`
Grouped report: `Docs/researches/groups/group-002964-3ab0c1be9f54_research.md`

## `sources/bpf-next/drivers/pci/setup-cardbus.c`
- Purpose: CardBus-specific bridge sizing, programming, and bus-number extension logic.
- Important symbols:
  - Tunables `pci_cardbus_io_size` and `pci_cardbus_mem_size`, overridden by boot params parsed in `pci_setup_cardbus()`.
  - `pci_cardbus_resource_alignment()`: alignment policy mirrors reserved CardBus window sizes.
  - `pci_bus_size_cardbus_bridge()`: reserves two IO windows and one or two MEM windows, depending on prefetch support, and can place optional growth into `realloc_head`.
  - `pci_setup_cardbus_bridge()`: programs CardBus IO/MEM base/limit registers from assigned bridge resources.
  - `pci_cardbus_scan_bridge_extend()`: second-pass bus-number assignment for CardBus, with reserved subordinate bus numbers for future hotplugged PCI-to-PCI bridges.
- Dependencies: PCI config-space access, bridge resources defined in `struct pci_dev`, EA fixed bus-number support, and generic bus lookup/add/update helpers.
- Integration role: special-case path used by `setup-bus.c` for CardBus bridges, where window policy and bus numbering differ from normal PCIe/PCI bridges.
- Risks:
  - Prefetch capability is probed by toggling bridge-control bits; behavior assumes compliant hardware.
  - Reserved bus-number logic is conservative and can interact with existing/hotplugged numbering in non-obvious ways.
- Study notes: compare this file with normal bridge handling in `setup-bus.c`; CardBus uses fixed reservations rather than child-resource-driven sizing.
