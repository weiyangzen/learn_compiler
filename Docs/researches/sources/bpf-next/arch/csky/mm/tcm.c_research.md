# Research: sources/bpf-next/arch/csky/mm/tcm.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/mm/tcm.c`
Maps ITCM/DTCM into fixmap virtual space, copies linker-placed TCM sections into RAM, and exposes a `gen_pool` allocator over remaining TCM memory. It validates configured RAM bases, builds PTEs at `FIX_TCM`, flushes TLB entries, logs mapped regions, and provides `tcm_alloc/free`. This is tightly coupled to linker script sections and Kconfig addresses; risks are configuration errors and split ITCM/DTCM size arithmetic.
