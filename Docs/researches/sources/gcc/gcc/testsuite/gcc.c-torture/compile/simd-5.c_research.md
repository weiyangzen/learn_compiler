# Research: sources/gcc/gcc/testsuite/gcc.c-torture/compile/simd-5.c

Context note: /* c is now {-5, -3} */

## Purpose
This file is a GCC c-torture compile-only regression test. It keeps a minimized reproducer around `main` so the testsuite can re-check a compiler edge case involving GNU attributes, vector/SIMD types. The file is intentionally self-contained and exists to exercise parser, optimizer, RTL expansion, or code-generation paths rather than to implement reusable program logic.

## Important APIs/Data Structures
Named functions under test: `main`. Compiler builtins referenced: `__builtin_printf`.

## Control Flow
There is no runtime oracle requirement; successful compilation itself is the primary pass condition. Within the reproducer, GCC is forced through control concentrated in `main`. That keeps the interesting expression graph alive long enough for front-end lowering and later optimization/codegen stages to encounter the original bug shape.

## Dependencies
It avoids external project-local dependencies and relies almost entirely on the compiler plus any implicit libc declarations tolerated by the selected dialect. The source depends on GNU C extensions, so behavior is tied to GCC-compatible front ends. Vector tests additionally depend on target SIMD support or target-specific flags when the directives enable them.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles this file under the `gcc.c-torture` rules. Compile-only cases integrate at the compiler boundary: they are valuable when a bug would previously crash GCC, ICE, warn incorrectly, or mis-handle legalization before link/run.

## Risks
Because this is compile-only, it does not prove runtime correctness; it only guards against regressions visible during compilation. Some reduced reproducers rely on undeclared library calls, which is acceptable for historical GCC stress tests but less portable across stricter modes.

## Test/Build Signals
Primary signal: GCC must accept the translation unit without an internal compiler error or incorrect compile-time failure.
