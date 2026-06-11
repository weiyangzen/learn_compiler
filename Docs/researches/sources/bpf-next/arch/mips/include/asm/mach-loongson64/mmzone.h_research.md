# Research: sources/bpf-next/arch/mips/include/asm/mach-loongson64/mmzone.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/mmzone.h`
Purpose: NUMA address decoding for Loongson64. It defines `NODE_ADDRSPACE_SHIFT`, `pa_to_nid`, `nid_to_addrbase`, and `prom_init_numa_memory()`, integrating physical address layout with NUMA memory initialization. Risks/study: the node-ID extraction is hard-coded to high physical address bits.
