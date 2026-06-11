# Research: sources/bpf-next/arch/s390/include/asm/idle.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/idle.h`
Defines per-CPU idle accounting state in `struct s390_idle_data` and exports two sysfs device attributes. Important fields include counts, accumulated time, entry timestamps, and `mt_cycles_enter[8]` for multithreading/cycle tracking. Integration is per-CPU stats plus device/sysfs exposure; study note is that update policy and units are external to this header.
