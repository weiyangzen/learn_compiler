# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-15-invalid.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-15-invalid.s`
Negative cases for `bfdot`, stressing illegal operand kinds, ZA target sizes, bad tuple lengths, bad lane indices, invalid `vgx` mode, malformed grouped tuples, and even malformed ZA subrange syntax like `w8, 0:3`. It checks scalar-indexed, scalar-broadcast, tuple-broadcast, and tuple-tuple dot-product syntaxes. This is a dense error-surface map for BF16 dot-product parsing.
