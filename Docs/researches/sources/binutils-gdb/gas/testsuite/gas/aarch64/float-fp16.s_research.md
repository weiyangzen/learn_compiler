# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/float-fp16.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/float-fp16.s`
Broad positive coverage for half-precision scalar FP support: compares/selects, `fmov`, unary/binary/ternary arithmetic, convert/widen/narrow, rounding, fixed/int conversions, and scalar register moves across `h/s/d`. Important symbols are helper macros `sdp1src/2src/3src` and conversion macros; integration role is core FP16 parser/encoder coverage, with risk mainly in scope breadth rather than source complexity.
