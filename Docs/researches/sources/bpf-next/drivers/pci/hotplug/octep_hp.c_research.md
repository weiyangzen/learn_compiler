# Research: sources/bpf-next/drivers/pci/hotplug/octep_hp.c

Source group: `group-002957-88f5bcbaff84`
Grouped report: `Docs/researches/groups/group-002957-88f5bcbaff84_research.md`

## `sources/bpf-next/drivers/pci/hotplug/octep_hp.c`
Purpose: Marvell OCTEON hotplug controller driver exposing sibling PCI functions as hotplug slots; `octep_hp_controller_setup()` enables BAR0/MMIO/MSI-X, `octep_hp_pci_probe()` registers one `hotplug_slot` per non-controller function, and IRQ/workqueue flow converts MMIO interrupt bitmasks into slot enable/disable actions. Dependencies/integration: uses `pci_hp_register()`/`pci_hp_deregister()`, `pci_scan_single_device()` / `pci_stop_and_remove_bus_device_locked()`, MSI-X vectors derived by `OCTEP_HP_INTR_VECTOR()`, and devm cleanup actions; main risks are concurrent iteration over `slot_list` without explicit list lock in command handling, dependence on slot-number bitmasks matching function enumeration order, and disable/reenable semantics that physically remove already-probed sibling functions during controller probe.
