# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/vsetq_lane_f16_bounds.c

## Purpose
tests lane-set intrinsics that replace one vector lane with a scalar input. Its success criterion is a front-end range diagnostic for an invalid lane index, not successful code generation. Compilation is expected to fail with the embedded `dg-error` matcher.

## Important APIs/Data Structures
- `vsetq_lane_f16`
- `float16x8_t`
- `float16_t`
- `float16x8_t foo (float16_t a, float16x8_t b)`

## Control Flow
The file defines 1 thin wrapper function(s) (`foo`) that pass their parameters almost directly into the target intrinsic family. This keeps optimization noise low and makes backend lowering easy to inspect.
This is a compile-only negative test: the wrapper intentionally supplies an invalid immediate so GCC must reject the call with the expected range diagnostic.

## Dependencies
- `arm_mve.h` supplies the MVE intrinsic declarations, overloaded aliases, vector typedefs, and predicate typedefs used by the test.
- Effective-target gate: `dg-require-effective-target arm_v8_1m_mve_fp_ok `.
- Compile options: `dg-add-options arm_v8_1m_mve_fp `; `dg-additional-options "-O2" `.

## Integration Points
- The file participates in the GCC DejaGnu `gcc.target/arm/mve/intrinsics` compile-test matrix for Arm MVE.
- It cross-checks the typed intrinsic spellings and, where present, the overloaded alias forms: `vsetq_lane_f16`.

## Risks
- The test is tightly coupled to exact assembler regexes. Backend refactors that preserve semantics but change mnemonic spelling, predication scaffolding, or formatting can still fail it.
- The diagnostic matcher embeds expected wording for the invalid argument, so front-end message churn can break the test even if bounds checking still works.

## Test/Build Signals
- Variant classification: negative bounds-diagnostic test.
- Wrapper count: 1; intrinsic call count: 1.
- Primary signals: `diagnostic: passing 9 to argument 3 of 'vsetq_lane_f16', which expects a value in the range \[0, 7\]`.
