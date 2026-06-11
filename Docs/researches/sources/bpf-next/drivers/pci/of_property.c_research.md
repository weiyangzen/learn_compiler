# Research: sources/bpf-next/drivers/pci/of_property.c

Source group: `group-002958-781c097560c8`
Grouped report: `Docs/researches/groups/group-002958-781c097560c8_research.md`

## `sources/bpf-next/drivers/pci/of_property.c`
- Purpose: synthesizes PCI device and host-bridge DT properties for dynamic OF nodes. It builds `ranges`, `reg`, `interrupts`, `interrupt-map`, `compatible`, `bus-range`, and address/size cell properties from PCI resource/config data.
- Important symbols/config: Open Firmware PCI address encoding is centralized in `of_pci_set_address()` and `of_pci_get_addr_flags()`; bridge vs endpoint nodes get different property sets.
- Dependencies/integration/risk: used by the dynamic OF node support in `of.c`. Risks are encoding correctness, especially `interrupt-map` synthesis, resource filtering, and bridge-vs-endpoint differences.
