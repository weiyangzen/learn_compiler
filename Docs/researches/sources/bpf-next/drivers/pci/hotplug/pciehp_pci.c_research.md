# Research: sources/bpf-next/drivers/pci/hotplug/pciehp_pci.c

Source group: `group-002957-88f5bcbaff84`
Grouped report: `Docs/researches/groups/group-002957-88f5bcbaff84_research.md`

## `sources/bpf-next/drivers/pci/hotplug/pciehp_pci.c`
Purpose: PCI enumeration/removal backend for PCIe hotplug, adding newly present devices with `pci_scan_slot()`/`pci_bus_add_devices()` and removing them with reverse-order `pci_stop_and_remove_bus_device()` traversal. Dependencies/integration: called from `board_added()` / `remove_board()` in `pciehp_ctrl.c`, protected by `pci_lock_rescan_remove()`, and deliberately drops `reset_lock` during bind/unbind to avoid AB-BA deadlocks; risks are assumptions about device presence at `devfn 0`, `dsn` cache updates only from function 0, and removal semantics differing for safe vs surprise unplug.
