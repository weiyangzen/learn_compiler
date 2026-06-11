# Research: sources/binutils-gdb/gas/testsuite/gas/mips/option-pic-relax-4.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/option-pic-relax-4.s`
Another long-branch relaxation case, but with an explicit delay-slot `nop` and a halfword-sized gap (`0x7ffe << 1`). The key risk is boundary-sensitive relaxation when the exact encoded distance is near a cutoff.
