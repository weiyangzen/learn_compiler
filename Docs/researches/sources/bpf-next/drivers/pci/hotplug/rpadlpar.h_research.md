# Research: sources/bpf-next/drivers/pci/hotplug/rpadlpar.h

Source group: `group-002957-88f5bcbaff84`
Grouped report: `Docs/researches/groups/group-002957-88f5bcbaff84_research.md`

## `sources/bpf-next/drivers/pci/hotplug/rpadlpar.h`
Purpose: tiny public header for RPA DLPAR I/O slot control, exposing sysfs init/exit and add/remove entrypoints. Integration role: bridge between sysfs glue (`rpadlpar_sysfs.c`) and core runtime operations (`rpadlpar_core.c`); no logic here, but study notes should track that the user-facing unit of control is a DRC name string.
