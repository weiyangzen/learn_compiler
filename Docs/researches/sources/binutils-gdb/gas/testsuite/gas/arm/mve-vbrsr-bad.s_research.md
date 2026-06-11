# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vbrsr-bad.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vbrsr-bad.s`
Negative test for `vbrsr`, rejecting unsupported widths, wrong operand classes, and illegal IT/VPST predication. It exercises a less-common MVE bit-reverse/shift-style instruction whose parser path could otherwise inherit overly general rules.
