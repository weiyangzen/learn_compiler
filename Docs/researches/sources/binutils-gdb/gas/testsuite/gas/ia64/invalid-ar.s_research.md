# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/invalid-ar.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/invalid-ar.s`
Negative unit-classification test for IA-64 application registers, verifying which `arN` and named ARs are legal on M versus I units. It systematically uses `mov.i` on M-only ARs and `mov.m` on I-only ARs, so its integration role is architectural operand-class diagnostics rather than execution. Study note: the comments encode the access-class rules and are effectively the spec summary for the file.
