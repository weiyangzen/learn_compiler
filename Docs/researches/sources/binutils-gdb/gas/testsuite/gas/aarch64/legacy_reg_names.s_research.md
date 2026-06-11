# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/legacy_reg_names.s

Source group: `group-000214-430e37987d2a`
Grouped report: `Docs/researches/groups/group-000214-430e37987d2a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/legacy_reg_names.s`
Compatibility test for legacy register spellings such as `r0.w` alongside vector element syntax. It protects parser support for old aliases; risk is that such compatibility code is easy to break during cleanup.
