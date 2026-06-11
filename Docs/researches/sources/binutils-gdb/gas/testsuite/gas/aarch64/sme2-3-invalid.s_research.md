# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-3-invalid.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-3-invalid.s`
Negative matrix for grouped `ld1d` addressing, mirroring the byte-load invalid file but for 64-bit elements and scaled indexed addressing (`lsl #3`). It rejects bad tuple shapes, wrong predicates, illegal base/index classes, wrong shift amounts, and malformed strided pair/quad lists. This is strict address and tuple-shape validation for doubleword multi-vector ops.
