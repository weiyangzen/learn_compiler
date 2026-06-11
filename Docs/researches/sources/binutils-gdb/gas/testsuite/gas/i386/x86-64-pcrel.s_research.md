# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-pcrel.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-pcrel.s`
Purpose: tests PC-relative expression handling in immediates. Important items: `(xtrn - .)` vs plain `$xtrn`, multiple destination widths including `movabsq`, and alignment padding. Integration role: relocation vs absolute-expression emission in 64-bit mode. Risks/study notes: useful for distinguishing immediate symbol references from explicit PC-relative arithmetic.
