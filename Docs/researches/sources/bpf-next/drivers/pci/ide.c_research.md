# Research: sources/bpf-next/drivers/pci/ide.c

Source group: `group-002958-781c097560c8`
Grouped report: `Docs/researches/groups/group-002958-781c097560c8_research.md`

## `sources/bpf-next/drivers/pci/ide.c`
- Purpose: PCIe IDE selective-stream management. It discovers IDE capability (`pci_ide_init()`), reserves active stream IDs/stream indices, allocates per-endpoint IDE contexts (`pci_ide_stream_alloc()`), registers them in sysfs, programs selective stream RID/address association registers, and enables/disables/tears down streams.
- Important symbols/config: `__sel_ide_offset()` computes config-space layout from `ide_cap`, link-stream count, stream index, and address-association count; `pci_ide_partner` models EP/RP programming state; host bridge tracks stream-resource pools via `ida`; reserved inactive streams are forced to `PCI_IDE_RESERVED_STREAM_ID`.
- Dependencies/integration/risk: depends on PCIe topology helpers (`pcie_find_root_port`, `pci_find_host_bridge`, SR-IOV RID helpers), sysfs, `ida`, and `linux/pci-ide.h` register definitions. Risks include partial setup ordering, assumptions that all selective streams have identical address-association counts, and silent resource-pool exhaustion returning `NULL`/`-EBUSY`.
