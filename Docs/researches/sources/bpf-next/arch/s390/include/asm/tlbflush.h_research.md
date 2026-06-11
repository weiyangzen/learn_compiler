# Research: sources/bpf-next/arch/s390/include/asm/tlbflush.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/tlbflush.h`
Implements local, ASCE-specific, global, and lazy mm/kernel TLB flush paths using `ptlb`, `idte`, and `cspg`. The header encodes the architecture’s expensive flush semantics, including `gmap_asce` handling and a `flush_count`/CPU-mask protocol around mm context state.
