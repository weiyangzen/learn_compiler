# Research: sources/bpf-next/arch/sh/mm/numa.c

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/mm/numa.c`
- Purpose: NUMA node boot-memory setup for extra SH memory blocks.
- Important symbols: `setup_bootmem_node()` bolts PMB mapping, adds memblock range, allocates node-local `pglist_data`, and marks node online.
- Dependencies/integration: used by platform/arch code to register additional nodes beyond node 0.
- Risks/study notes: explicitly rejects `nid <= 0`; assumes node-local `pgdat` can be memblock-allocated from the node itself.
