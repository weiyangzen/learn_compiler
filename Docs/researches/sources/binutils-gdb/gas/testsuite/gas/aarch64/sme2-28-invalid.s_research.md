# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-28-invalid.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-28-invalid.s`
Negative companion for grouped rounding-narrow shifts (`sqrshrn`, `sqrshrun`, `uqrshrn`), checking bad tuple starts, bad immediate ranges, and wrong source widths. It is simpler than `sme2-27-invalid.s` because only the narrowing forms are in scope. Integration role is precise range and arity validation.
