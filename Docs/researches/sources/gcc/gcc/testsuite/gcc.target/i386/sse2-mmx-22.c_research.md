# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse2-mmx-22.c

## Purpose
This compile-only regression test checks that GCC lowers `sse2-mmx-22.c` to the expected SSE2-oriented instruction sequence for _mm_empty. The source is intentionally small so backend instruction selection or optimization regressions are easy to detect from the emitted assembly.

## Important APIs/Data Structures
- Key functions: `foo`.
- SIMD/MMX intrinsics used directly: `_mm_empty`.
- DejaGnu final checks scan for `scan-assembler-times "emms" 1 { target ia32`, `scan-assembler-not "emms" { target { ! ia32`, which acts as the externally visible success contract for code generation.

## Control Flow
There is no runtime execution path. GCC only needs to parse and optimize the declared globals and helper functions, after which DejaGnu inspects the generated output for `scan-assembler-times "emms" 1 { target ia32`, `scan-assembler-not "emms" { target { ! ia32`.

## Dependencies
- Headers/includes: `mmintrin.h`.
- Primary codegen flags come from `dg-options`: `-O2 -msse2`.
- Extra conditional flags are added with `dg-additional-options`: `-mno-mmx`.

## Integration Points
- It exercises GCC's x86 intrinsic headers directly, so changes in builtin declarations, header macros, or backend expansion can change behavior here.
- Its final pass/fail state also depends on DejaGnu pattern scans, so it integrates with backend assembly/tree-dump expectations rather than only runtime comparisons.

## Risks
- Assembler or dump-pattern matching is intentionally strict, which makes the test sensitive to harmless mnemonic spelling, scheduling, or pattern-selection changes in the backend.
- MMX/SSE interaction is a recurring edge here; missing state cleanup or different register allocation around MMX builtins can produce non-obvious failures.

## Test/Build Signals
- DejaGnu mode: `compile`.
- Build flags: `-O2 -msse2`.
- Post-build checks: `scan-assembler-times "emms" 1 { target ia32`, `scan-assembler-not "emms" { target { ! ia32`.
