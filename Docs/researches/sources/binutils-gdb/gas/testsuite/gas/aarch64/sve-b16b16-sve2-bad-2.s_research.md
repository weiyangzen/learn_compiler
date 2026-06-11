# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-b16b16-sve2-bad-2.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-b16b16-sve2-bad-2.s`
Comprehensive negative test for SVE2 BF16 arithmetic (`bfadd`, `bfmax*`, `bfmin*`, `bfmla`, `bfmls`, `bfmul`, `bfsub`, `bfclamp`). It stresses wrong widths, bad predicate qualifiers, illegal lane indices, tuple syntax where scalar syntax is expected, and problematic `movprfx` compositions. Study note: this file is effectively the operand-typing spec for the SVE2 BF16 instruction family.
