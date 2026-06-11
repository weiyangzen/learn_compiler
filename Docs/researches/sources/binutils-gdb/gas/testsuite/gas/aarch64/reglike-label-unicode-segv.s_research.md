# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/reglike-label-unicode-segv.s

Source group: `group-000214-430e37987d2a`
Grouped report: `Docs/researches/groups/group-000214-430e37987d2a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reglike-label-unicode-segv.s`
Regression for a crash-class bug: a Unicode label resembling a register name (`x0é`) followed by `udf x0é`. The key role is parser robustness around identifier classification and non-ASCII handling.
