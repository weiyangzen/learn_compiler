# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-2.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-2.s`
Broad positive suite for the same byte load/store families, but including more tuple-list forms like `{z0.b, z8.b}` and `{z0.b, z4.b, z8.b, z12.b}` in addition to contiguous ranges. It covers plain, non-temporal, immediate VL-offset, and indexed-address forms. Study note: together with the invalid file, this is the best reference for the assembler’s accepted grouped-memory syntax.
