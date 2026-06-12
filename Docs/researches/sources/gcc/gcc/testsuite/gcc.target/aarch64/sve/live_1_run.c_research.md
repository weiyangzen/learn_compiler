# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/live_1_run.c

## Purpose
Acts as the runtime companion for `sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/live_1.c`. It builds concrete input arrays, calls the helper functions defined in the included source, and aborts on the first semantic mismatch so the testsuite proves the vectorized lowering is correct on SVE hardware rather than only pattern-matching assembly.

## Important APIs/data structures
Visible helpers or generated entry points include volatile, optimize, main. Key macros include N, OP, TEST_LOOP. Header dependencies visible in the file are "live_1.c". Local include integration points are sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/live_1.c.

## Control flow
Control flow is centered on `main`: it initializes source buffers, calls the included helper functions, iterates back over the outputs, and triggers `__builtin_abort` immediately on mismatch. The file contains 2 explicit loop(s) and reuses the compile-side helpers volatile, optimize.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives. It includes "live_1.c". Local source/template coupling is present through sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/live_1.c.

## Integration points
Integration is mainly between the C test harness, the vectorizer or ACLE builtin expander, and the AArch64 SVE code generator that the final assembler checks observe.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width. Runtime companions also protect against semantic regressions that would not show up in compile-only assembler pattern tests.

## Test/build signals
`dg-do`: run { target { aarch64_sve_hw } }. `dg-options`: "-O2 -ftree-vectorize -fno-inline". This is a runtime test gated by SVE hardware effective-target checks and explicit `__builtin_abort` validation.
