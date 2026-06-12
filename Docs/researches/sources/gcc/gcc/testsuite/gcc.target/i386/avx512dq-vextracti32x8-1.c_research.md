# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512dq-vextracti32x8-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512dq-vextracti32x8-1.c` is a compile-only intrinsic mapping test in `GCC's i386 AVX-512 testsuite`. It exercises `_mm512_extracti32x8_epi32, _mm512_mask_extracti32x8_epi32, _mm512_maskz_extracti32x8_epi32` and uses DejaGnu scans to confirm that GCC emits the intended AVX-512 instruction forms.

## Important APIs/Data Structures
- Defined functions: `avx512dq_test`.
- Intrinsics and builtins under test: `_mm512_extracti32x8_epi32, _mm512_mask_extracti32x8_epi32, _mm512_maskz_extracti32x8_epi32`.

## Control Flow
The source is a set of independent helper functions (avx512dq_test). Each helper performs one intrinsic call or data-movement idiom, and the testsuite validates the emitted code rather than any runtime return value.

## Dependencies
Included headers: `<immintrin.h>`. Compile options: `"-mavx512dq -O2"`. The file also depends on DejaGnu recognizing its `dg-final` assertions after compilation or execution.

## Integration Points
The primary integration point is GCC's x86 frontend-to-backend path for AVX-512 builtins and intrinsics, especially how the i386 backend lowers them into specific EVEX instruction forms. The test also integrates with `<immintrin.h>` or `<x86intrin.h>` wrappers that map user-facing names such as `_mm512_extracti32x8_epi32, _mm512_mask_extracti32x8_epi32, _mm512_maskz_extracti32x8_epi32` onto builtins.

## Risks
These tests are sensitive to backend instruction selection and assembler pretty-printing, so legitimate refactors can break them without changing user-visible semantics.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-mavx512dq -O2"`.
- `dg-final` directives: 3 total, including 0 raw assembler scans, 3 counted assembler scans, 0 negative assembler scans, 0 tree-dump scans, and 0 counted tree-dump scans.
