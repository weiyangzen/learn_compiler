# Research: sources/bpf-next/drivers/pci/hotplug/rpaphp.h

Source group: `group-002957-88f5bcbaff84`
Grouped report: `Docs/researches/groups/group-002957-88f5bcbaff84_research.md`

## `sources/bpf-next/drivers/pci/hotplug/rpaphp.h`
Purpose: shared definitions for the RPA PCI hotplug driver, including RTAS constants, slot states, `struct slot`, debug macros, and prototypes across `rpaphp_*` files. Dependencies/integration: central contract between core, PCI sensor/power logic, and slot registration code; study notes should follow how `slot->state`, `attention_status`, `bus`, and `hotplug_slot` are jointly maintained.
