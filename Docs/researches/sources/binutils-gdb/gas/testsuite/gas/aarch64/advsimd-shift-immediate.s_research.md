# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-shift-immediate.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-shift-immediate.s`
Assembler acceptance matrix for AdvSIMD shift-by-immediate encodings: it enumerates signed/unsigned shifts, rounding, saturating, insert, and narrowing forms across lane widths, vector sizes, register extremes (`v0`/`v31`), and boundary immediates. It depends only on GAS AArch64 AdvSIMD parsing/encoding, serves as broad operand-space coverage, and its main risk is manual-list maintenance drift or missed invalid-boundary pairing because no macros document the intended coverage pattern.
