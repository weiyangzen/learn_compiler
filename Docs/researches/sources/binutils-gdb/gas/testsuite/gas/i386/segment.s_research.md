# Research: sources/binutils-gdb/gas/testsuite/gas/i386/segment.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/segment.s`
Small test for moving segment registers to/from memory with and without explicit `w` suffixes; `.psize 0` and `.p2align` are cosmetic; role is segment-register operand parsing and aliasing (`mov` vs `movw`); risk is accidental size inference errors.
