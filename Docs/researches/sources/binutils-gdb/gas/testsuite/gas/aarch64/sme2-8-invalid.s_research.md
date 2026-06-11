# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-8-invalid.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-8-invalid.s`
Negative test for SME2 tile/vector transfer and table-lookup instructions: `zero`, `movt`, `ldr`, `luti2`, and `luti4`. It checks malformed `zt0` syntax, illegal indices, wrong register classes, unsupported element widths, bad tuple layouts, and misuse of the special table register; this protects several independent parser branches. Study note: `zt0` is treated as a special architectural object with far tighter syntax than normal `z` registers.
