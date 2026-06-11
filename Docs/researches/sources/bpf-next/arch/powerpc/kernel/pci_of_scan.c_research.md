# Research: sources/bpf-next/arch/powerpc/kernel/pci_of_scan.c

Source group: `group-000822-18a65d8d54d8`
Grouped report: `Docs/researches/groups/group-000822-18a65d8d54d8_research.md`

## `sources/bpf-next/arch/powerpc/kernel/pci_of_scan.c`
- Purpose: device-tree-driven PCI enumeration helpers shared by 32-bit and 64-bit PowerPC.
- Important symbols/config: `pci_parse_of_flags()`, `of_create_pci_dev()`, `of_scan_pci_bridge()`, `of_scan_bus()`, `of_rescan_bus()`. `of_pci_parse_addrs()` populates BAR resources from `assigned-addresses` or `reg`.
- Dependencies: OF properties (`reg`, `assigned-addresses`, `ranges`, `bus-range`), PCI core dev/bus constructors, platform bus/resource translation helpers.
- Integration role: converts OF-described topology and resources into live `pci_dev` / `pci_bus` objects when PHBs use `PCI_PROBE_DEVTREE`.
- Risks: property parsing is strict about cell lengths and silently falls back in some cases; when only `reg` exists, resources are marked `IORESOURCE_UNSET`, pushing later fixup/assignment responsibility elsewhere.
- Study notes: read this as the OF enumeration front-end to the generic PCI core. Bridge scanning recursively combines OF topology discovery with later `pcibios_setup_bus_self()` fixups.
