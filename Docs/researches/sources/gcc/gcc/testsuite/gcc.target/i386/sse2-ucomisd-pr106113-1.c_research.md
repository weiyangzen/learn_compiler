# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse2-ucomisd-pr106113-1.c

## Purpose
This compile-only regression test checks that GCC lowers `sse2-ucomisd-pr106113-1.c` to the expected SSE2-oriented instruction sequence for _mm_ucomieq_sd, _mm_ucomilt_sd, _mm_ucomile_sd, _mm_ucomigt_sd. The source is intentionally small so backend instruction selection or optimization regressions are easy to detect from the emitted assembly.

## Important APIs/Data Structures
- Key functions: `sse2_ucomisd_test`.
- SIMD/MMX intrinsics used directly: `_mm_ucomieq_sd`, `_mm_ucomilt_sd`, `_mm_ucomile_sd`, `_mm_ucomigt_sd`, `_mm_ucomige_sd`, `_mm_ucomineq_sd`.
- Important target-facing types: `__m128d`.
- DejaGnu final checks scan for `scan-assembler-times "ucomisd\[ \\t\]+\[^\n\]*\[^\n\]*%xmm\[0-9\]+(?:\n|\[ \\t\]+#)" 6`, `scan-assembler-times "jp" 2`, which acts as the externally visible success contract for code generation.

## Control Flow
There is no runtime execution path. GCC only needs to parse and optimize the declared globals and helper functions, after which DejaGnu inspects the generated output for `scan-assembler-times "ucomisd\[ \\t\]+\[^\n\]*\[^\n\]*%xmm\[0-9\]+(?:\n|\[ \\t\]+#)" 6`, `scan-assembler-times "jp" 2`.

## Dependencies
- Headers/includes: `xmmintrin.h`.
- Primary codegen flags come from `dg-options`: `-msse2 -O2`.

## Integration Points
- It exercises GCC's x86 intrinsic headers directly, so changes in builtin declarations, header macros, or backend expansion can change behavior here.
- Its final pass/fail state also depends on DejaGnu pattern scans, so it integrates with backend assembly/tree-dump expectations rather than only runtime comparisons.

## Risks
- Assembler or dump-pattern matching is intentionally strict, which makes the test sensitive to harmless mnemonic spelling, scheduling, or pattern-selection changes in the backend.
- `volatile` objects are used to pin observable behavior, which means optimizer differences may still move the file between 'valid stress test' and 'too brittle' if code motion assumptions change.

## Test/Build Signals
- DejaGnu mode: `compile`.
- Build flags: `-msse2 -O2`.
- Post-build checks: `scan-assembler-times "ucomisd\[ \\t\]+\[^\n\]*\[^\n\]*%xmm\[0-9\]+(?:\n|\[ \\t\]+#)" 6`, `scan-assembler-times "jp" 2`.
