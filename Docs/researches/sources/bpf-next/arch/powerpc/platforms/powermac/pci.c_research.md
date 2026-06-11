# Research: sources/bpf-next/arch/powerpc/platforms/powermac/pci.c

Source group: `group-000845-33aa4380c44b`
Grouped report: `Docs/researches/groups/group-000845-33aa4380c44b_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powermac/pci.c`
- Purpose: PowerMac PCI host bridge setup and fixups across Bandit/Chaos/Grackle/UniNorth on PPC32 and U3 AGP/HT plus U4 PCIe on PPC64.
- Important symbols/config: `pmac_add_bridge()`, `pmac_pci_init()`, `pmac_pci_controller_ops`, per-host config-space ops (`macrisc_pci_ops`, `chaos_pci_ops`, `u3_ht_pci_ops`, `u4_pcie_pci_ops`), and several fixups (`fixup_k2_sata`, `fixup_u4_pcie`, CardBus/IDE/USB fixups on PPC32).
- Dependencies: OF PCI tree and ranges parsing, early config access helpers, PowerMac feature calls for powering GMAC/FireWire, PCI core fixup macros, and host-bridge-specific register mappings.
- Integration role: `setup.c` wires `discover_phbs` to `pmac_pci_init()`. The code discovers PHBs from OF, sets config-space access methods, normalizes bus ranges, installs PCI/OF matching helpers, and performs platform-specific enable/disable after enumeration.
- Risks: bridge-specific config-space addressing is hardware-sensitive; even comments note UniNorth readback quirks and U4 hidden root-bridge topology. PPC32 enable hooks intentionally power devices on and off around probing, so sequencing bugs can leave config space stale or inaccessible.
- Study notes: read by bridge family. The most architecture-specific logic lives in config accessors; the most integration-heavy logic lives in `pmac_pci_enable_device_hook()` and `pmac_pcibios_after_init()`.
