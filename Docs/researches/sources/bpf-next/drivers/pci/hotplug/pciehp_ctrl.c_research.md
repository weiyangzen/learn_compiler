# Research: sources/bpf-next/drivers/pci/hotplug/pciehp_ctrl.c

Source group: `group-002957-88f5bcbaff84`
Grouped report: `Docs/researches/groups/group-002957-88f5bcbaff84_research.md`

## `sources/bpf-next/drivers/pci/hotplug/pciehp_ctrl.c`
Purpose: slot state machine and policy layer for PCIe hotplug: button-press debounce, surprise/safe removal handling, enable/disable request orchestration, and transitions through `BLINKING*`, `POWER*`, `ON/OFF` states. Dependencies/integration: calls hardware helpers from `pciehp_hpc.c` (`pciehp_power_on_slot()`, `pciehp_check_link_status()`, indicators) and enumeration helpers from `pciehp_pci.c`; major risks are concurrency around `state_lock` vs `reset_lock`, surprise-removal handling depending on link/presence events, and user sysfs requests waiting on IRQ-thread completion via `requester`.
