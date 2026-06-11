# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-2-sve2p1.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-2-sve2p1.s`
Positive `ld1b`/`ldnt1b`/`st1b`/`stnt1b` coverage explicitly labeled for SVE2p1-style syntax, using contiguous tuples, strided pair/quad register lists, base+VL immediate, and base+index addressing. It validates predicate-as-counter registers (`pn8`, `pn15`) and both load/store non-temporal variants. This integrates as a feature-specific acceptance suite for streaming multi-vector memory ops.
