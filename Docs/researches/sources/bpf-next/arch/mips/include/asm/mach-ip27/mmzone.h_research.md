# Research: sources/bpf-next/arch/mips/include/asm/mach-ip27/mmzone.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ip27/mmzone.h`
Purpose: NUMA node data structures for IP27. It defines `pa_to_nid`, `struct hub_data`, `struct node_data`, `__node_data[]`, and `hub_data(n)`, integrating page allocator state with SGI HUB/node-local metadata. Risks/study: this is a foundational ABI between MM and SGI SN support.
