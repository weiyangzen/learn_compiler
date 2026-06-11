# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/ls64-invalid.s

Source group: `group-000214-430e37987d2a`
Grouped report: `Docs/researches/groups/group-000214-430e37987d2a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/ls64-invalid.s`
Negative test for the LS64 extension’s register-number restrictions: `ld64b/st64b` require even `Xt <= 22`, and `st64bv/st64bv0` constrain operand pairing. It is a pure validator test and good for studying architectural register-class limits.
