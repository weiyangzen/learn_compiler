# Research: sources/binutils-gdb/sim/testsuite/mips/r6-fpu.s

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/mips/r6-fpu.s`
- Purpose/config: large MIPS64r6 FPU regression covering R6 fused ops, comparisons, rounding/classification, min/max families, select ops, and `bc1eqz/bc1nez`. It starts with the R6 qNaN-format check (`0x7fc00000`, IEEE-754-2008 style).
- Key symbols/deps/integration/risks: driven almost entirely by `utils-r6.inc` macros `r6ck_2s/2d/3s/3d` plus `fp_assert`; tests both scalar single and double encodings as raw bit patterns. This is a core simulator conformance file, but it is macro-heavy and data-driven, so bugs in expected bit patterns or in doubleword lane extraction (`mfhc1/mfc1`) can invalidate many cases at once.
