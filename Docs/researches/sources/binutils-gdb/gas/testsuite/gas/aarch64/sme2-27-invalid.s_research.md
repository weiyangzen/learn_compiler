# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-27-invalid.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-27-invalid.s`
Negative suite for grouped immediate rounding shifts `sqrshr`, including wrong dest widths, wrong tuple lengths, illegal immediate ranges, wrong source widths, and using `.equ` aliases as non-immediate operands without `#` where invalid. It also includes comments noting “double error” cases. Integration role is to verify both parser and immediate-range diagnostics.
