# Research: sources/bpf-next/arch/mips/pci/pci-legacy.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pci/pci-legacy.c`
Purpose: legacy MIPS PCI subsystem glue centered on `struct pci_controller` registration and bus scanning. Key symbols: global `controllers` list, `register_pci_controller()`, `pcibios_scanbus()`, `pci_load_of_ranges()`, `pcibios_enable_device()`, and `pcibios_fixup_bus()`. Dependencies: Linux PCI root-bus APIs, OF range parsing, arch hooks like `pcibios_map_irq` and `pcibios_plat_dev_init`. Integration role: platforms populate `pci_controller`s; this file claims resources, scans buses, assigns/claims bridge resources, and adds devices at `subsys_initcall`. Risks/study notes: resource conflicts silently skip bus scan; `io_map_base` unset only warns; behavior diverges heavily between `PCI_PROBE_ONLY` firmware-assigned mode and kernel-assignment mode.
