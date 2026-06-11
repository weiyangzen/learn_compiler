# Research: sources/binutils-gdb/gas/testsuite/gas/mips/relax-offset.s

Source group: `group-000261-ba8496208b12`
Grouped report: `Docs/researches/groups/group-000261-ba8496208b12_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/relax-offset.s`
Offset-relaxation regression in PIC code: `foo` uses `.abicalls`, `.cpload`, and `beq $4,$0, bar + 4` across 128 KiB to test branch-to-symbol-plus-offset relaxation; key dependencies are PIC prologue directives and long-distance layout.
