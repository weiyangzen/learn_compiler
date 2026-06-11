# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-25-invalid.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-25-invalid.s`
Negative tests for saturating grouped conversions `sqcvt`, `sqcvtu`, `uqcvt`, covering illegal dest/source widths, misaligned tuples, and wrong tuple lengths. It also demonstrates family-specific source size expectations, e.g. `.s -> .h/.b` and `.d -> .h`. This is mostly width/arity validation.
