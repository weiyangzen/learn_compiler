# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/ldnf1sh_u32.c

## Purpose
This test file validates GCC AArch64 SVE lowering for non-faulting halfword load with sign-extension into the destination lane width into unsigned 32-bit lanes. It is an assembly-pattern test rather than a behavioral runtime test: each wrapper function exists to prove that a specific ACLE spelling produces the expected mnemonic and addressing mode.

## Important APIs/Data Structures
- Macros: `TEST_LOAD`.
- Intrinsics under test: `svldnf1sh_u32`, `svldnf1sh_vnum_u32`.
- Vector/result types referenced in the file: `svuint32_t`.
- The test bodies consistently model SVE predicate `p0`, vector operands/results in `z0`/`z1`, and scalar address inputs in `x0`/`x1`.

## Control Flow
Every wrapper produced by `TEST_LOAD` is straight-line: load through one ACLE intrinsic, return the vector result, and let the final dg check compare the implementation against the annotated assembly pattern. The sequence moves through plain base-pointer loads, pointer-plus-index address formation, vnum forms that move by whole vector lengths, positive and negative VL-scaled displacements.

## Dependencies
- Includes only `test_sve_acle.h`, which provides the `TEST_LOAD*` scaffolding and the `check-function-bodies` test harness glue.
- The file is skipped when `-DSTREAMING_COMPATIBLE` is present, so the coverage deliberately excludes streaming-compatible configurations.
- The final assembly-body check is gated to non-ILP32 targets with `{ target { ! ilp32 } }`.
- The expected backend surface is encoded directly in regex comments for `ldnf1sh`, `ret`, `add`, `incb`, `dech`, `cnth`, `madd`.

## Integration Points
- This file exercises the non-faulting load path, tying ACLE overload resolution to the backend’s `ldnf1*` instruction selection and VL-scaled addressing support.

## Risks
- The regexes assume specific choices for VL-based address updates such as `inc*`, `dec*`, `add`, or `madd`; alternative legal code generation can create brittle failures.
- Unsigned destination types combined with sign-extending loads make type-lowering bugs easier to miss if only the mnemonic is checked and not the semantic reinterpretation.

## Test/Build Signals
- The file defines 16 test function(s): `ldnf1sh_u32_base`, `ldnf1sh_u32_index`, `ldnf1sh_u32_1`, `ldnf1sh_u32_7`, `ldnf1sh_u32_8`, `ldnf1sh_u32_m1`, ....
- Successful compilation should produce assembly matching regex comments centered on the `ldnf1sh` instruction with the predicate form `p0/z`.
- VL-scaling signals come from helper(s) `svcntw`, which drive the positive/negative displacement and `vnum` coverage.
- Build-time success implies the typed ACLE entry points lower consistently across direct, indexed, and whole-vector-number addressing.
