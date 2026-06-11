# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-cond-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-cond-bad.s`
Purpose: negative conditional-select pseudo family test. Important symbols/config: bad `cset` arity, illegal `sp/pc`, IT-block misuse around `csinc/csinv/csneg`. Dependencies: Armv8.1-M conditional select instruction validation. Integration role: ensures pseudo-like forms obey operand and IT rules. Risks/study: comments absent, but bad register choices signal intent.
