# Research: sources/bpf-next/drivers/pci/hotplug/shpchp_pci.c

Source group: `group-002958-781c097560c8`
Grouped report: `Docs/researches/groups/group-002958-781c097560c8_research.md`

## `sources/bpf-next/drivers/pci/hotplug/shpchp_pci.c`
- Purpose: hot-add/hot-remove of downstream devices for an SHPC slot. `shpchp_configure_device()` scans the target slot, adds bridges, assigns resources, reconfigures PCIe settings, and publishes devices; `shpchp_unconfigure_device()` removes all functions in the slot.
- Important symbols/config: slot targeting is by `p_slot->device` on the bridge subordinate bus; global PCI rescan/remove exclusion is enforced by `pci_lock_rescan_remove()`.
- Dependencies/integration/risk: integrates SHPC slot events with generic PCI enumeration/removal (`pci_scan_slot()`, `pci_hp_add_bridge()`, `pci_bus_add_devices()`, `pci_stop_and_remove_bus_device()`). Risk is limited visibility: it assumes the slot maps to one device number and removes all functions there.
