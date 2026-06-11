# Research: sources/bpf-next/arch/s390/include/asm/sysinfo.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/sysinfo.h`
Wraps the `stsi` instruction and declares many system/topology information block formats for levels 1/2/3/15, plus service-level registration hooks. It is an ABI-heavy description header used for machine, LPAR, VM, and topology discovery; packed layout, bitfield interpretation, and the `stsi()` condition-code convention are the critical details.
