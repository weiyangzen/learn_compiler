# Research: sources/bpf-next/arch/sparc/kernel/pci.c

Source group: `group-000889-2b494475b17c`
Grouped report: `Docs/researches/groups/group-000889-2b494475b17c_research.md`

## `sources/bpf-next/arch/sparc/kernel/pci.c`
Purpose: core UltraSPARC PCI host-controller support, including fault-tolerant config-space pokes, OF-based PCI enumeration, PBM root-bus creation, resource parsing, sysfs OF path export, legacy VGA resource claiming, and MSI hooks. Important symbols are `pci_config_read*/write*()`, `pci_parse_of_addrs()`, `of_create_pci_dev()`, `of_scan_pci_bridge()`, `pci_scan_one_pbm()`, `pci_domain_nr()`, and OF slot-name helpers. Dependencies include PBM data structures from `pci_impl.h`, OF platform devices created earlier, ASI physical-bypass accesses, SPARC-specific PCI resource offsets, and optional MSI/SR-IOV support. Integration role: bridges firmware-described PCI topology into Linux `pci_bus`/`pci_dev` objects on sparc64, then claims resources and exposes OF metadata in sysfs. Risks/study notes: config access is guarded by global poke state for machine-check/fault recovery, OF resources are trusted heavily, and some firmware quirks are handled explicitly (`SUNW,simba`, duplicated child nodes, 64-bit prefetch fixups).
