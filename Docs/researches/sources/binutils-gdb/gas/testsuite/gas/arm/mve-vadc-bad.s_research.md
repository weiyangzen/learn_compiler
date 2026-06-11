# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vadc-bad.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vadc-bad.s`
Negative test for `vadc`/`vadci`, rejecting unsupported element sizes and invalid IT/VPST predication patterns. Since carry-propagating ops often have narrower encodings, this file exists to keep GAS from treating them like general ternary vector arithmetic.
