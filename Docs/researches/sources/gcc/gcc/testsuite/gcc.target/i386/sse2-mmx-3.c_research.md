# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse2-mmx-3.c

## Purpose
This compile-only regression test checks that GCC lowers `sse2-mmx-3.c` to the expected SSE2-oriented instruction sequence for _mm_cvtpi32_ps. The source is intentionally small so backend instruction selection or optimization regressions are easy to detect from the emitted assembly.

## Important APIs/Data Structures
- Key functions: `foo`.
- SIMD/MMX intrinsics used directly: `_mm_cvtpi32_ps`.
- Important target-facing types: `__m128`, `__m64`.
- DejaGnu final checks scan for `scan-assembler "cvtdq2ps"`, `scan-assembler-not "cvtpi2ps"`, `scan-assembler-not "%mm"`, which acts as the externally visible success contract for code generation.

## Control Flow
There is no runtime execution path. GCC only needs to parse and optimize the declared globals and helper functions, after which DejaGnu inspects the generated output for `scan-assembler "cvtdq2ps"`, `scan-assembler-not "cvtpi2ps"`, `scan-assembler-not "%mm"`.

## Dependencies
- Headers/includes: `xmmintrin.h`.
- Primary codegen flags come from `dg-options`: `-O2 -msse2 -mno-mmx`.

## Integration Points
- It exercises GCC's x86 intrinsic headers directly, so changes in builtin declarations, header macros, or backend expansion can change behavior here.
- Its final pass/fail state also depends on DejaGnu pattern scans, so it integrates with backend assembly/tree-dump expectations rather than only runtime comparisons.

## Risks
- Assembler or dump-pattern matching is intentionally strict, which makes the test sensitive to harmless mnemonic spelling, scheduling, or pattern-selection changes in the backend.

## Test/Build Signals
- DejaGnu mode: `compile`.
- Build flags: `-O2 -msse2 -mno-mmx`.
- Post-build checks: `scan-assembler "cvtdq2ps"`, `scan-assembler-not "cvtpi2ps"`, `scan-assembler-not "%mm"`.
