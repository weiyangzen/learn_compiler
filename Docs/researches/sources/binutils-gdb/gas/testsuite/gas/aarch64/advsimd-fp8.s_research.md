# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-fp8.s

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-fp8.s`
- Purpose: positive test for AArch64 FP8 vector instructions.
- Important symbols/configuration: macros `cvrt_lowerhalf`, `cvrt_upperhalf`, `fscale_gen`, `fcvtn_to_fp8`; covers source/destination register extremes and both half/single-precision narrowing cases.
- Dependencies: FP8 mnemonic support and vector element-shape parsing.
- Integration role: happy-path counterpart to `advsimd-fp8-fail.s`.
- Risks: focuses on operand/register variety more than boundary immediates or negative cases.
- Study notes: `fcvtn` vs `fcvtn2` separation encodes lower-half vs upper-half narrowing behavior.
