# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512dq-vbroadcast-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512dq-vbroadcast-2.c` is a compile-time register-allocation and code-generation test for avx512dq vbroadcast 2. It pins values in high-numbered vector registers to ensure AVX-512 forms survive lowering and register assignment.

## Important APIs/Data Structures
- Defined functions: `f1, f2, f3, f4`.
- Intrinsics and builtins under test: `_mm256_broadcastsi128_si256, _mm256_broadcast_ps, _mm256_broadcast_pd`.
- Inline-assembly register anchors: `xmm16`.

## Control Flow
Each helper moves an input into a specific architectural register, fences that value with empty inline assembly, performs one intrinsic or scalar idiom, and then fences again so register assignment remains visible to the assembler scan.

## Dependencies
Included headers: `<x86intrin.h>`. Compile options: `"-O2 -mavx512vl -mavx512dq"`. The file also depends on DejaGnu recognizing its `dg-final` assertions after compilation or execution.

## Integration Points
The primary integration point is GCC's x86 frontend-to-backend path for AVX-512 builtins and intrinsics, especially how the i386 backend lowers them into specific EVEX instruction forms. The test also integrates with `<immintrin.h>` or `<x86intrin.h>` wrappers that map user-facing names such as `_mm256_broadcastsi128_si256, _mm256_broadcast_ps, _mm256_broadcast_pd` onto builtins.

## Risks
These tests are sensitive to backend instruction selection and assembler pretty-printing, so legitimate refactors can break them without changing user-visible semantics. Register-pinning cases are especially brittle because minor register-allocation changes can alter the exact high-register usage that the scan expects.

## Test/Build Signals
- `dg-do`: `compile { target { ! ia32 } }`.
- `dg-options`: `"-O2 -mavx512vl -mavx512dq"`.
- `dg-final` directives: 4 total, including 4 raw assembler scans, 0 counted assembler scans, 0 negative assembler scans, 0 tree-dump scans, and 0 counted tree-dump scans.
