# Research: sources/bpf-next/arch/s390/include/asm/numa.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/numa.h`
Single arch NUMA setup hook: `numa_setup()` is real only under `CONFIG_NUMA`, otherwise an empty inline stub. Integration is entirely configuration-driven. No topology data structures are defined here.
