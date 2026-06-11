# Research: sources/bpf-next/drivers/pci/hotplug/pci_hotplug_core.c

Source group: `group-002957-88f5bcbaff84`
Grouped report: `Docs/researches/groups/group-002957-88f5bcbaff84_research.md`

## `sources/bpf-next/drivers/pci/hotplug/pci_hotplug_core.c`
Purpose: generic PCI hotplug core that creates/removes sysfs slot attributes, wraps driver registration lifecycle (`__pci_hp_register()`, `pci_hp_add()`, `pci_hp_del()`, `pci_hp_destroy()`), and exposes link-change suppression helpers (`pci_hp_ignore_link_change()`, `pci_hp_unignore_link_change()`, `pci_hp_spurious_link_change()`). Dependencies/integration: every hotplug backend plugs `struct hotplug_slot_ops` into this layer, which conditionally creates `power`, `attention`, `latch`, `adapter`, and `test` files and emits `KOBJ_ADD`; key risks are old parsing APIs (`simple_strtoul()`), capability-dependent sysfs surface, and subtle ordering/barrier semantics around `PCI_LINK_CHANGING`/`PCI_LINK_CHANGED`.
