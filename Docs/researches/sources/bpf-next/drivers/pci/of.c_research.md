# Research: sources/bpf-next/drivers/pci/of.c

Source group: `group-002958-781c097560c8`
Grouped report: `Docs/researches/groups/group-002958-781c097560c8_research.md`

## `sources/bpf-next/drivers/pci/of.c`
- Purpose: PCI/Open Firmware integration. It binds PCI devices/buses to OF nodes, discovers host-bridge MSI domains, parses DT host-bridge `ranges`/`dma-ranges`, resolves PCI INTx through OF interrupt maps, supports dynamic OF node creation/removal, and parses miscellaneous PCI DT properties.
- Important symbols/config: `devm_of_pci_bridge_init()` wires `bridge->swizzle_irq = pci_common_swizzle` and `map_irq = of_irq_parse_and_map_pci`; `of_pci_check_probe_only()` toggles `PCI_PROBE_ONLY`; helpers parse `linux,pci-domain`, `max-link-speed`, slot power limits, and equalization presets.
- Dependencies/integration/risk: ties PCI core to DT, resource management, IRQ domains, and dynamic OF changesets. Risk is high interface breadth: interrupt parsing without per-device nodes falls back to manual swizzling/tree walking, and dynamic node creation has many revert paths.
