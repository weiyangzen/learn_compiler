# Research: sources/bpf-next/drivers/pci/hotplug/rpaphp_pci.c

Source group: `group-002957-88f5bcbaff84`
Grouped report: `Docs/researches/groups/group-002957-88f5bcbaff84_research.md`

## `sources/bpf-next/drivers/pci/hotplug/rpaphp_pci.c`
Purpose: RTAS-backed sensor/power handling for RPA slots plus slot enable path that maps firmware presence/power to PCI bus discovery and configuration. Dependencies/integration: uses `rtas_get_sensor()` / direct `rtas_call()` for EEH-sensitive cases, `rtas_set_power_level()`, `pci_find_bus_by_node()`, and `pci_hp_add_devices()`; main risks are nuanced RTAS error translation/retry behavior, EEH-recovery special casing in `__rpaphp_get_sensor_state()`, and dependence on device-tree child presence for non-empty slots.
