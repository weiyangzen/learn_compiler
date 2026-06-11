# Research: sources/bpf-next/arch/m68k/include/asm/bitops.h

Source group: `group-000759-0360fa175d3a`
Grouped report: `Docs/researches/groups/group-000759-0360fa175d3a_research.md`

## `sources/bpf-next/arch/m68k/include/asm/bitops.h`
- m68k-specific bit operations with instruction selection by CPU family: ColdFire uses register-based `bset/bclr/bchg`, simple 68k uses memory forms, and newer cores can use bitfield instructions (`bfset/bfclr/bfchg`, `bfffo`) for dynamic bit positions and find-first operations.
- Integration role is the arch backend for `<linux/bitops.h>`. Important study notes are the big-endian bit-numbering transform (`nr ^ 31`) and the split between atomic test/set/clear/change operations and generic non-atomic helpers included at the end.
