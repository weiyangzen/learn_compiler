# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-fp16.s

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-fp16.s`
- Purpose: broad positive test for half-precision floating-point AdvSIMD and scalar FP instructions, while also covering single/double variants of many ops.
- Important symbols/configuration: many macros (`three_same`, `sthree_same`, `tworeg_zero`, `tworeg_misc`, `indexed_elem`, `across_lanes`, `scalar_pairwise`, `shift_imm`, etc.) generate large opcode/type matrices.
- Dependencies: FP16 feature support plus general AdvSIMD FP parser coverage.
- Integration role: major regression corpus for vector/scalar FP instruction families, modified immediates, indexed elements, reductions, pairwise ops, and shift-immediate conversions.
- Risks: dense macro expansion makes debugging failures harder; this is coverage-heavy but not self-describing on expected encodings.
- Study notes: comments are organized by architectural instruction class, which is the best entry point for reading it.
