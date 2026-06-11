# Research: sources/binutils-gdb/gas/testsuite/gas/arm/relax_branch_align.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/relax_branch_align.s`
Thumb branch-relaxation case with local labels, `beq`/`bne`, an `.align 2`, and a `.rept` block sized to pressure displacement ranges. It checks that branch-size/offset decisions stay correct when alignment and filler data move targets; risk is off-by-alignment relaxation bugs.
