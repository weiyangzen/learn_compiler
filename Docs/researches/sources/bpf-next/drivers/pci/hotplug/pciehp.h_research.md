# Research: sources/bpf-next/drivers/pci/hotplug/pciehp.h

Source group: `group-002957-88f5bcbaff84`
Grouped report: `Docs/researches/groups/group-002957-88f5bcbaff84_research.md`

## `sources/bpf-next/drivers/pci/hotplug/pciehp.h`
Purpose: shared interface for PCIe hotplug implementation, defining `struct controller`, state constants (`OFF_STATE`..`ON_STATE`), event/request flags (`DISABLE_SLOT`, `RERUN_ISR`), slot-capability helpers, and all cross-file function prototypes. Dependencies/integration: central contract among `pciehp_core.c`, `pciehp_ctrl.c`, `pciehp_hpc.c`, and `pciehp_pci.c`, plus PCIe port service infrastructure from `portdrv.h`; study focus should be controller fields coupling locking (`ctrl_lock`, `state_lock`, `reset_lock`), interrupt state (`pending_events`, `ist_running`), and user-facing hotplug slot state.
