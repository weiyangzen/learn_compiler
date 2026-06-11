# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-tailpredloop-bad.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-tailpredloop-bad.s`
Negative tail-predication loop test for `wlstp`, `dlstp`, `letp`, and related loop setup/exit instructions in Thumb mode. It stresses illegal IT-block use, forbidden base registers (`pc`, `sp`), malformed label usage, and wrong operand counts; this is important because loop-control mnemonics are parser-special and easy to overaccept.
