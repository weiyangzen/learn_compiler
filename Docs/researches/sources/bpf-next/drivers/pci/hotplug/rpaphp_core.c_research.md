# Research: sources/bpf-next/drivers/pci/hotplug/rpaphp_core.c

Source group: `group-002957-88f5bcbaff84`
Grouped report: `Docs/researches/groups/group-002957-88f5bcbaff84_research.md`

## `sources/bpf-next/drivers/pci/hotplug/rpaphp_core.c`
Purpose: main RPA hotplug driver bootstrap and slot discovery/registration logic, including DRC property parsing (`rpaphp_check_drc_props*()`), slot-type filtering, enable/disable ops for the generic hotplug core, and boot-time enumeration of `pci` OF nodes. Dependencies/integration: depends on RTAS, OF DRC metadata, EEH initialization, and slot alloc/register helpers from `rpaphp_slot.c`; risks include multiple DRC metadata formats, embedded-vs-hotpluggable slot ambiguity, and state updates that reflect firmware sensor values more than live PCI enumeration.
