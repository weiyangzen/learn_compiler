# Research: sources/bpf-next/drivers/pci/controller/pcie-rcar.h

Source group: `group-002952-23ac3cb66154`
Grouped report: `Docs/researches/groups/group-002952-23ac3cb66154_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-rcar.h`
- Purpose: Shared register map, bit definitions, constants, common struct declarations, and helper prototypes for the R-Car PCIe host/endpoint drivers.
- Important symbols/configuration: Defines config/control registers (`PCIECAR`, `PCIECCTLR`, `PCIECDR`, `PCIETCTLR`, `PCIEMSIFR`, etc.), inbound/outbound mapping registers, capability-space offsets/macros (`RCONF`, `REXPCAP`, `RVCCAP`), link-state bits, and limits like `RCAR_PCI_MAX_RESOURCES` and `MAX_NR_INBOUND_MAPS`.
- Dependencies: Linux kernel macros/types (`BIT`, `GENMASK`, `struct resource_entry`, `struct device`).
- Integration role: ABI-like contract inside this driver family; both host and endpoint implementations assume these offsets/macros are stable and correct.
- Risks: Hardware-specific limits are embedded here, especially `MAX_NR_INBOUND_MAPS 6`; higher layers assume paired entries for 64-bit inbound mappings, so exhaustion can happen quickly. The header mixes root-port and endpoint register concepts, so misuse across modes would be easy.
- Study notes: Keep this open while reading the `.c` files; many “magic” register writes there are directly named here.
