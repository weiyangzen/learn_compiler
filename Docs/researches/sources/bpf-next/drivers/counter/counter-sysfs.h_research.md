# Research: sources/bpf-next/drivers/counter/counter-sysfs.h

Source group: `group-001214-7c34821f61e1`
Grouped report: `Docs/researches/groups/group-001214-7c34821f61e1_research.md`

## `sources/bpf-next/drivers/counter/counter-sysfs.h`
Internal header exporting `counter_sysfs_add()`. Dependency surface is just `<linux/counter.h>`. Integration role: used by core registration. No substantive risk beyond keeping declaration in sync with the implementation.
