# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-24-invalid.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-24-invalid.s`
Negative coverage for narrowing FP/BF16 conversions `bfcvt`, `bfcvtn`, `fcvt`, `fcvtn`. Errors include null operands, wrong source tuple sizes, wrong destination widths, and invalid source element types. This primarily validates width discipline between grouped FP source tuples and single vector destinations.
