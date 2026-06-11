# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/armv8_4-a-illegal.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/armv8_4-a-illegal.s`
Negative coverage for Armv8.4-A additions, checking illegal immediates for `RMIF` and illegal offseting for `LDAPURB`. It integrates as operand-range validation for newly added instructions; the main study note is that only one load form is used because all siblings share the same modifier encoding path.
