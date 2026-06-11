# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/bitfield-alias.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/bitfield-alias.s`
Alias-form test for bitfield instructions using macros to generate `sxt*`, `uxt*`, shifts, and insert/extract aliases over several boundary widths. It depends on assembler alias lowering and shared dump comparison with canonical forms; the study note is that the source encodes intent in aliases while binary identity is validated elsewhere.
