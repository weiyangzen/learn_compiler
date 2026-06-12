# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfcmp_sor.c

## Purpose
This file validates the signaling ordered compare predicate for LSX floating-point vectors. It ensures the compare returns true masks only for ordered operand pairs while preserving the signaling predicate variant's lowering path.

## Important APIs/data structures
- `__lsx_vfcmp_sor_s` and `__lsx_vfcmp_sor_d` are the only intrinsics used.
- `__m128`, `__m128d`, and `__m128i` represent source values and mask outputs.
- `ASSERTEQ_64` checks the result masks.

## Control flow
The test runs as a straight sequence of cases. It starts with many single-precision patterns, then includes double-precision checks. Each case directly initializes the vector bits, records the expected ordered mask, invokes the intrinsic, and asserts without any shared helper logic.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- `-mlsx -w -fno-strict-aliasing`

## Integration points
The source is integrated into GCC's LoongArch LSX runtime regression suite. Its narrow focus on the signaling ordered predicate makes it useful when backend changes touch compare condition encoding or exception-related compare forms.

## Risks
- Ordered vs unordered intent is encoded only through chosen literals and expected masks.
- The file does not document why particular patterns should be ordered, so future maintainers may need external ISA knowledge.
- A single wrong expected mask can obscure whether the implementation or the test is at fault.

## Test/build signals
- Passing confirms exact mask behavior for signaling ordered comparisons on both widths.
- Assertion failures would usually indicate that the compiler emitted the wrong compare condition or mishandled exceptional encodings.
- Because this file is predicate-specific, it gives cleaner diagnostic signal than a mixed-operation test.
