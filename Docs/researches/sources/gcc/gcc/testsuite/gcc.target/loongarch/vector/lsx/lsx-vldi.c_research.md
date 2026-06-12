# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vldi.c

## Purpose
This runtime testcase validates the LSX `vldi` intrinsic directly by checking that several encoded immediates produce the expected fully materialized vector bit patterns.

## Important APIs/data structures
- `__lsx_vldi`: materializes an LSX vector from a special immediate encoding.
- `__lsx_vpickve2gr_hu`: incidental extractor used once and unrelated to the core validation.
- `__m128i`: expected and actual vector result type.
- `ASSERTEQ_64(__LINE__, expected, actual)`: output comparison helper.

## Control flow
`main` contains a short linear list of checks. For each immediate, the expected `__m128i_result` is written explicitly, `__lsx_vldi` is called with that immediate, and the returned vector is compared to the expected pattern. The chosen immediates cover repeated-byte patterns and other special encodings that mirror the compile-time materialization logic tested in `lsx-vldi-2.c`.

## Dependencies
- `../simd_correctness_check.h` for runtime assertions.
- `<lsxintrin.h>` for the `vldi` intrinsic and vector types.
- DejaGNU options `-mlsx -w -fno-strict-aliasing`.

## Integration points
This file is the runtime complement to the assembly-scan `vldi` test. Together they validate both sides of the feature: compile-time selection of `vldi` and the architectural runtime meaning of the encoded immediate values.

## Risks
- Immediate semantics are opaque without LSX documentation, so the link between an integer literal like `1187` and the expected byte pattern is not self-evident.
- The test covers only a handful of immediates and therefore samples the encoding space rather than exhausting it.
- One incidental extraction call is present but does not contribute to the main purpose.

## Test/build signals
- Runtime signal: exact vector equality for each tested immediate.
- Build signal: GCC must accept `__lsx_vldi` under `-mlsx`.
- Because it verifies concrete bit patterns, the file provides a direct semantic check for `vldi` decoding at execution time.
