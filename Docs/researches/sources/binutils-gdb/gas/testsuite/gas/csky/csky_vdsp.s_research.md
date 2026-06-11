# Research: sources/binutils-gdb/gas/testsuite/gas/csky/csky_vdsp.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/csky/csky_vdsp.s`
Purpose: large CSKY vector DSP corpus covering vector loads/stores, scalar-vector moves, lane moves/dups, unary/binary/ternary arithmetic, comparisons, permutations, saturation, shifts, multiplies, and many type/rounding suffixes. Symbols are only `vdsp_instructions`; the file is an opcode-table stress test. Risk/study: enormous syntax surface, so failures here often indicate parser or suffix dispatch bugs.
