# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vmod-2.c

## Purpose
Exercises unsigned LSX vector modulo intrinsics across byte, halfword, word, and doubleword element widths. The file is a correctness test that checks remainder behavior for equal operands, zero numerators, large divisors, mixed-pattern inputs, and wrap-prone values.

## Important APIs/Data Structures
- `__lsx_vmod_bu`, `__lsx_vmod_hu`, `__lsx_vmod_wu`, `__lsx_vmod_du`: unsigned per-lane modulo intrinsics under test.
- `__m128i`: primary vector container for inputs, outputs, and expected values.
- `ASSERTEQ_64(__LINE__, expected, actual)`: harness macro from `simd_correctness_check.h` used to validate the 128-bit result as two 64-bit chunks.
- The test populates vectors by writing through `unsigned long *` aliases into `__m128i` lanes.

## Control Flow
`main()` is a straight-line sequence of cases. Each case assigns two 64-bit halves of `__m128i_op0` and `__m128i_op1`, fills `__m128i_result` with the expected lane-wise remainder, calls one modulo intrinsic, and immediately asserts equality. The file groups cases by intrinsic family: first byte-unsigned modulo, then halfword-unsigned, then word-unsigned, then doubleword-unsigned.

## Dependencies
- `../simd_correctness_check.h` for `ASSERTEQ_64`.
- `<lsxintrin.h>` for LSX intrinsic declarations.
- GCC DejaGnu option pragma `-mlsx -w -fno-strict-aliasing`, showing the test expects LSX enabled and suppresses warnings while relying on alias-heavy setup code.

## Integration Points
This source fits into the GCC LoongArch LSX testsuite as a runtime intrinsic validation. It depends on compiler support for emitting LSX modulo instructions or equivalent lowering, and on the shared SIMD correctness harness used by neighboring tests in the same folder.

## Risks
- The test uses manual aliasing into `__m128i`, so it relies on the specific compilation flags and vector layout assumptions used by this testsuite.
- Coverage is value-based rather than exhaustive; failures in unrepresented divisor corner cases could still exist.
- There is no explicit divide-by-zero case, so behavior for zero divisors is intentionally not documented here.

## Test/Build Signals
- The `dg-options` line is the main build signal: compile for LSX with warnings suppressed and strict aliasing disabled.
- Successful execution is silent; any mismatch trips `ASSERTEQ_64` with the current `__LINE__`, which helps localize the failing modulo case.
