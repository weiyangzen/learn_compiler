# Research: sources/bpf-next/arch/loongarch/include/asm/bitops.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/bitops.h`
Architecture glue for bitops, mostly selecting generic implementations. The main config fork is `CONFIG_32BIT_REDUCED`, which swaps builtin ffs/fls helpers for generic ones, while atomic/non-atomic/lock/ext2 helpers come from asm-generic. Integration role is lightweight: it mainly establishes which generic primitives are valid for this arch, so study which operations are truly arch-specific versus inherited.
