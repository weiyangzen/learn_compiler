# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vhaddw-2.c

## Purpose
This testcase covers the unsigned LSX widening half-add family. It verifies that unsigned byte, halfword, word, and doubleword lanes are widened before addition and that the backend preserves zero-extension semantics instead of signed extension.

## Important APIs/data structures
- `__lsx_vhaddw_hu_bu`, `__lsx_vhaddw_wu_hu`, `__lsx_vhaddw_du_wu`, `__lsx_vhaddw_qu_du`: unsigned widening half-add intrinsics.
- `__m128i`: container for all input and expected output vectors.
- `ASSERTEQ_64(__LINE__, expected, actual)`: comparison helper for each generated result.

## Control flow
`main` is a deterministic list of intrinsic checks. Each block initializes two operands, sets an expected vector, invokes one unsigned `vhaddw` variant, and validates the result immediately. The cases are chosen to expose unsigned-only behavior: values with high bits set, all-ones lanes, mixed nonzero patterns, and combinations that would differ materially under signed interpretation.

## Dependencies
- `../simd_correctness_check.h` for runtime assertion support.
- `<lsxintrin.h>` for LSX intrinsics and vector typedefs.
- DejaGNU options `-mlsx -w -fno-strict-aliasing`.

## Integration points
This file complements `lsx-vhaddw-1.c` by covering the unsigned half of the same instruction family. Together they give the GCC LoongArch backend a paired regression signal for widening-add lowering, lane packing, and signedness-sensitive semantics.

## Risks
- Unsigned semantics are represented indirectly through expected constants rather than commented formulas, so review requires external knowledge of LSX behavior.
- The test is narrowly targeted at direct builtin invocation and does not cover optimization interactions in surrounding code.
- Pointer-based vector initialization remains aliasing-sensitive outside the supplied testsuite flags.

## Test/build signals
- Runtime signal: every `ASSERTEQ_64` must pass.
- Build signal: GCC must parse and lower the full unsigned `vhaddw` family under `-mlsx`.
- The presence of all four widening levels provides a useful regression check for zero-extension handling across the instruction family.
