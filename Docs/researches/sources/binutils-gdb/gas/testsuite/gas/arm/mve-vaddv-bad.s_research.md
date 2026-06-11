# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vaddv-bad.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vaddv-bad.s`
Negative test for `vaddv`/`vaddva` reducers, rejecting unsupported types, bad destination GPRs, and invalid IT/VPST usage. It protects the special reduction encoding from being parsed like ordinary vector arithmetic.
