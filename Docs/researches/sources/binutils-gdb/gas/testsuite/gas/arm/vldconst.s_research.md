# Research: sources/binutils-gdb/gas/testsuite/gas/arm/vldconst.s

Source group: `group-000222-0d4e57bd08f1`
Grouped report: `Docs/researches/groups/group-000222-0d4e57bd08f1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/vldconst.s`
Large NEON/VFP literal-pool stress test using macros `vlxr`, `vlxreq`, and `vlxrmi` to cover many `s`/`d` registers and constants. It studies pool layout, deduplication, alignment, conditional forms, and little-endian reuse of 4-byte slots for 8-byte literals.
