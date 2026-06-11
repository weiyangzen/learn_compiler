# Research: sources/bpf-next/drivers/platform/x86/intel_scu_pcidrv.c

Source group: `group-003088-68fd7b375601`
Grouped report: `Docs/researches/groups/group-003088-68fd7b375601_research.md`

## `sources/bpf-next/drivers/platform/x86/intel_scu_pcidrv.c`
Purpose: PCI frontend that instantiates the SCU IPC core from known Intel PCI IDs. Important symbols: `intel_scu_pci_probe()`, `pci_ids[]`, and `builtin_pci_driver(intel_scu_pci_driver)`. Dependencies/integration: enables the PCI device, passes BAR0 and IRQ into `intel_scu_ipc_register()`, and leaves removal to the lifetime model of the registered IPC device; because it is `builtin_pci_driver`, this path is intended for built-in platforms rather than loadable-module hotplug control. Study notes: this file is deliberately thin; all real IPC semantics live in `intel_scu_ipc.c`.
