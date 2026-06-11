# Research: sources/bpf-next/drivers/pci/hotplug/rpadlpar_sysfs.c

Source group: `group-002957-88f5bcbaff84`
Grouped report: `Docs/researches/groups/group-002957-88f5bcbaff84_research.md`

## `sources/bpf-next/drivers/pci/hotplug/rpadlpar_sysfs.c`
Purpose: sysfs control surface under `pci_slots_kset/control` with `add_slot` and `remove_slot` attributes that pass newline-trimmed DRC names to `dlpar_add_slot()` / `dlpar_remove_slot()`. Dependencies/integration: minimal wrapper over `rpadlpar_core.c`; risks are intentionally sparse validation (`nbytes >= MAX_DRC_NAME_LEN` returns 0, not error) and dependence on `pci_slots_kset` existence/order.
