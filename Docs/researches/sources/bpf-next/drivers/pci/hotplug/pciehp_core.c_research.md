# Research: sources/bpf-next/drivers/pci/hotplug/pciehp_core.c

Source group: `group-002957-88f5bcbaff84`
Grouped report: `Docs/researches/groups/group-002957-88f5bcbaff84_research.md`

## `sources/bpf-next/drivers/pci/hotplug/pciehp_core.c`
Purpose: PCIe hotplug service-driver front end that allocates slot ops (`init_slot()`), registers with the PCIe port service bus (`pcie_hp_init()`), publishes/unpublishes the hotplug slot, and handles PM suspend/resume interactions. Dependencies/integration: sits above `pcie_init()`/notification logic from `pciehp_hpc.c`, below generic `pci_hotplug_core`, and uses runtime-PM-safe wrappers around indicator/power/presence accessors; main risks are state resynchronization after resume (`cmd_busy`, stale slot events), reliance on subordinate bus existence, and split publication flow (`pci_hp_initialize()` then `pci_hp_add()`).
