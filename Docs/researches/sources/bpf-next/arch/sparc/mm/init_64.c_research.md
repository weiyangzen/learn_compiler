# Research: sources/bpf-next/arch/sparc/mm/init_64.c

Source group: `group-000895-46624281c99c`
Grouped report: `Docs/researches/groups/group-000895-46624281c99c_research.md`

## `sources/bpf-next/arch/sparc/mm/init_64.c`
Core of sparc64 MM bring-up and much of the runtime MM machinery. It handles firmware memory discovery, VA layout (`PAGE_OFFSET`, VA hole, `VMALLOC_END`), kernel remapping into locked TLB entries, KTSB/TSB patching and registration, NUMA parsing, memblock/node setup, kernel linear mapping construction with huge mappings, TLB context allocation/wrap, cache/TLB helpers, page-table allocation/free, hugepage TSB setup, page-protection initialization for sun4u/sun4v, and exported copy/highpage/flush routines.

Dependencies are extensive: PROM/MDESC/hypervisor APIs, TLB type detection, memblock, hugeTLB/THP, ADI, TSB miss handlers, and many exported globals consumed by assembly. This file is the main integration hub for sparc64 MM; main risks are the amount of early-boot patching/self-modifying code, architecture splits between sun4u and sun4v, and the correctness sensitivity of context, TSB, and huge linear mapping logic.
