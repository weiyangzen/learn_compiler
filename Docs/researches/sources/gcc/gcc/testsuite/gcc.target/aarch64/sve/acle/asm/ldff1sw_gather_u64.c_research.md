# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/ldff1sw_gather_u64.c

## Purpose
This test file validates GCC AArch64 SVE lowering for first-fault signed-word load that widens 32-bit memory elements into 64-bit lanes into unsigned 64-bit lanes. It is an assembly-pattern test rather than a behavioral runtime test: each wrapper function exists to prove that a specific ACLE spelling produces the expected mnemonic and addressing mode.

## Important APIs/Data Structures
- Macros: `TEST_LOAD_GATHER_SZ`, `TEST_LOAD_GATHER_ZS`.
- Intrinsics under test: `svextw_s64_x`, `svextw_u64_x`, `svextw_x`, `svldff1sw_gather_index_u64`, `svldff1sw_gather_offset_u64`, `svldff1sw_gather_s64index_u64`, `svldff1sw_gather_s64offset_u64`, `svldff1sw_gather_u64`, `svldff1sw_gather_u64base_index_u64`, `svldff1sw_gather_u64base_offset_u64`, `svldff1sw_gather_u64base_u64`, `svldff1sw_gather_u64index_u64`.
- Vector/result types referenced in the file: `svint64_t`, `svuint64_t`.
- The test bodies consistently model SVE predicate `p0`, vector operands/results in `z0`/`z1`, and scalar address inputs in `x0`/`x1`.

## Control Flow
Each generated test wrapper expands from `TEST_LOAD_GATHER_SZ` or `TEST_LOAD_GATHER_ZS` and immediately performs one gather intrinsic call. The file walks through tied and untied vector-base forms, scalar-offset addressing with immediates and register offsets, index-addressed forms that test scaled address generation, signed vector-offset overloads, unsigned vector-offset overloads, explicit extension-helper cases through `svextw_*` intrinsics, both base-vector-specific and overloaded gather spellings before `check-function-bodies` matches the emitted assembly comment blocks against the compiler output.

## Dependencies
- Includes only `test_sve_acle.h`, which provides the `TEST_LOAD*` scaffolding and the `check-function-bodies` test harness glue.
- The file is skipped when `-DSTREAMING_COMPATIBLE` is present, so the coverage deliberately excludes streaming-compatible configurations.
- The final assembly-body check is gated to non-ILP32 targets with `{ target { ! ilp32 } }`.
- The expected backend surface is encoded directly in regex comments for `ldff1sw`, `ret`, `mov`, `lsl`.

## Integration Points
- This file connects ACLE gather overload resolution to AArch64 SVE address-lowering rules, especially whether the compiler chooses vector-base, scalar-base-plus-vector-offset, or scaled-index encodings.
- The explicit `svextw_*` helper uses probe whether the compiler preserves intended signed or unsigned extension when folding vector offsets into the final memory operand.

## Risks
- These checks are sensitive to alternative but equivalent gather address materialization. A backend that selects a different temporary-register sequence than the regex expects can fail the test without changing semantics.
- Files with `svextw_*` cases are specifically exposed to regressions in signed-versus-unsigned extension handling for vector offsets.
- Unsigned destination types combined with sign-extending loads make type-lowering bugs easier to miss if only the mnemonic is checked and not the semantic reinterpretation.

## Test/Build Signals
- The file defines 33 test function(s): `ldff1sw_gather_u64_tied1`, `ldff1sw_gather_u64_untied`, `ldff1sw_gather_x0_u64_offset`, `ldff1sw_gather_m4_u64_offset`, `ldff1sw_gather_0_u64_offset`, `ldff1sw_gather_5_u64_offset`, ....
- Successful compilation should produce assembly matching regex comments centered on the `ldff1sw` instruction with the predicate form `p0/z`.
- Build-time success also implies the compiler accepts both the explicit gather intrinsic families and the overloaded aliases used in the paired macro arguments.
