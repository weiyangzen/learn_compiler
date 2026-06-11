# Research: sources/bpf-next/arch/powerpc/kernel/pci-hotplug.c

Source group: `group-000822-18a65d8d54d8`
Grouped report: `Docs/researches/groups/group-000822-18a65d8d54d8_research.md`

## `sources/bpf-next/arch/powerpc/kernel/pci-hotplug.c`
- Purpose: PCI hotplug add/remove support for PowerPC buses rooted in OF/PHB metadata.
- Important symbols/config: `pci_find_bus_by_node()`, `pcibios_release_device()`, `pci_hp_remove_devices()`, `pci_hp_add_devices()`, plus helper `traverse_siblings_and_scan_slot()`.
- Dependencies: `pci_dn` firmware data, bus children lists, PHB controller `probe_mode`, EEH cleanup expectations.
- Integration role: removes device subtrees safely, rescans OF-described hotplugged subtrees, and finishes by re-running resource claiming via `pcibios_finish_adding_to_bus()`.
- Risks: legacy-probe hotplug rescans selectively based on OF child/sibling traversal and bridge class detection; device-node/PCI-device lifetime coordination is delicate because `pci_dn` free is deferred.
- Study notes: contrast `PCI_PROBE_DEVTREE` versus `PCI_PROBE_NORMAL`; hotplug support largely reuses existing scan/resource helpers rather than inventing a separate path.
