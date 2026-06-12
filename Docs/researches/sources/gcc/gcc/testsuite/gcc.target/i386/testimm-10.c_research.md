# Research: sources/gcc/gcc/testsuite/gcc.target/i386/testimm-10.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/testimm-10.c` is a frontend and builtin-diagnostics regression that feeds intentionally invalid immediates or operand forms into x86 intrinsics so GCC emits the required compile-time errors instead of silently accepting out-of-range constants.

## Important APIs/Data Structures
- Defined functions: `test8bit, test1bit, test2bit, test4bit`.
- Target-facing builtins/intrinsics under test: `_mm512_permutex_epi64, _mm512_mask_permutex_epi64, _mm512_maskz_permutex_epi64, _mm512_shuffle_epi32, _mm512_mask_shuffle_epi32, _mm512_maskz_shuffle_epi32, _mm512_shuffle_i64x2, _mm512_mask_shuffle_i64x2, _mm512_maskz_shuffle_i64x2, _mm512_shuffle_i32x4, _mm512_mask_shuffle_i32x4, _mm512_maskz_shuffle_i32x4`.
- File-scope state or operands under test: `m512i, m512d, m512, m256i, m256d, m256, m128i, m128d, m128, mmask8, mmask16`.

## Control Flow
The control flow is intentionally trivial because the real contract is semantic checking during parsing and builtin expansion. Each helper function makes one or more intrinsic calls with illegal immediates so the compiler must reject them at compile time with the expected diagnostic text.

## Dependencies
- Direct compile options: `"-O0 -mavx512f"`.
- Headers used to expose target APIs or harness helpers: `x86intrin.h`.

## Integration Points
The integration point is between x86 intrinsic headers, builtin argument validation, and diagnostic emission. The backend should never see a valid expansion path for the out-of-range immediates; the frontend or builtin layer must stop compilation with the exact targeted error.

## Risks
- Diagnostic tests are sensitive to wording changes. A valid improvement to error text can still require coordinated updates to the matcher strings.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O0 -mavx512f"`.
- `dg-final` and related checks: 0 parsed directives; 0 raw assembler scans; 0 counted assembler scans; 0 negative assembler scans; 0 raw tree-dump scans; 0 counted tree-dump scans; 0 negative tree-dump scans; 126 expected diagnostics; 0 bogus-diagnostic guards.
