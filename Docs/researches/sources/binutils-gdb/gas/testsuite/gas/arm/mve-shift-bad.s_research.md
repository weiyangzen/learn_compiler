# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-shift-bad.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-shift-bad.s`
Negative corpus for MVE shift-family mnemonics like `asrl`, `lsll`, `sqrshrl`, `uqrshll`, `uqshlgt`, and `urshrlle`. It deliberately feeds illegal immediates, wrong register classes, malformed predication, and bad arities; integration-wise this is a reject-list test, and the study point is the exact immediate ranges and operand-shape rules.
