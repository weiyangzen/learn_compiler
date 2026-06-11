# Research: sources/bpf-next/drivers/pci/hotplug/rpadlpar_core.c

Source group: `group-002957-88f5bcbaff84`
Grouped report: `Docs/researches/groups/group-002957-88f5bcbaff84_research.md`

## `sources/bpf-next/drivers/pci/hotplug/rpadlpar_core.c`
Purpose: RPA dynamic logical partitioning core for adding/removing VIO slots, PCI slots, and PHBs by DRC name, with global serialization via `rpadlpar_mutex`. Dependencies/integration: searches OF tree with `rpaphp_check_drc_props()`, drives platform hooks such as `init_phb_dynamic()`, `remove_phb_dynamic()`, `vio_register_device_node()`, `pci_hp_add_devices()`, `pci_hp_remove_devices()`, and exports `dlpar_add_slot()` / `dlpar_remove_slot()` to sysfs; risks are node-type branching complexity, mixed OF/pci/vio lifetime rules, and error paths that can partially add/remove platform objects.
