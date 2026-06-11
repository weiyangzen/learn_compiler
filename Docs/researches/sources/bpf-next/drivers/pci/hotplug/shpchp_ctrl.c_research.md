# Research: sources/bpf-next/drivers/pci/hotplug/shpchp_ctrl.c

Source group: `group-002957-88f5bcbaff84`
Grouped report: `Docs/researches/groups/group-002957-88f5bcbaff84_research.md`

## `sources/bpf-next/drivers/pci/hotplug/shpchp_ctrl.c`
Purpose: SHPC event/state machine handling slot button/presence/latch/power-fault events, asynchronous workqueue processing, board add/remove flow, and sysfs enable/disable implementation. Dependencies/integration: orchestrates low-level SHPC helpers (`shpchp_power_on_slot()`, `shpchp_slot_enable()`, `shpchp_configure_device()`, LEDs, bus-speed helpers) and uses per-slot delayed work for 5-second button behavior; major risks are many interleaved state transitions, event handlers that mostly update cached status rather than enforce policy, AMD POGO errata sequencing, and coupling between power/bus-speed/resource configuration during `board_added()`.
