# Research: sources/bpf-next/drivers/pci/hotplug/shpchp.h

Source group: `group-002957-88f5bcbaff84`
Grouped report: `Docs/researches/groups/group-002957-88f5bcbaff84_research.md`

## `sources/bpf-next/drivers/pci/hotplug/shpchp.h`
Purpose: shared SHPC definitions for standard PCI hotplug controllers, including `struct controller`, `struct slot`, event/state constants, AMD errata helpers, register layout (`struct ctrl_reg` + offsets), and cross-file prototypes. Dependencies/integration: consumed by `shpchp_core.c` and `shpchp_ctrl.c` plus unseen low-level SHPC accessors; study notes should track the dual locking model (`crit_sect`, `cmd_lock`, per-slot `lock`) and the controller’s slot numbering/device-offset scheme.
