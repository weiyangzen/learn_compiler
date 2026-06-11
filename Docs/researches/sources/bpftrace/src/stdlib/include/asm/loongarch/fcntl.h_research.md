# Research: sources/bpftrace/src/stdlib/include/asm/loongarch/fcntl.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/loongarch/fcntl.h`
Purpose: full LoongArch-local copy of generic `fcntl` constants and structs rather than a thin include wrapper. Important symbols: `O_*`, `F_*`, `flock`, `flock64`, lock constants, and `f_owner_ex`. Dependencies: `linux/types.h` and `__BITS_PER_LONG`. Integration: gives the embedded include tree a self-contained LoongArch fcntl ABI. Risks/study notes: because this duplicates generic content inline, it has a higher drift/sync burden.
