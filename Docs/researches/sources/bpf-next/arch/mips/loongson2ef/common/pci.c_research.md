# Research: sources/bpf-next/arch/mips/loongson2ef/common/pci.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/common/pci.c`
Purpose: defines the Loongson2EF PCI host controller resources and programs CPU<->PCI mapping windows. `setup_pcimap()` writes multiple `LOONGSON_PCI*` and optional `ADDRWIN` registers, while `loongson2ef_pcibios_init()` sets `PCIBIOS_MIN_IO`, points `io_map_base` at `mips_io_port_base`, and registers the controller. Risks are almost entirely hardware-coupling and magic constants for windows, DMA, and arbiter behavior.
