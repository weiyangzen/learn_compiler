# Research: sources/gcc/gcc/testsuite/gcc.dg/cast-function-1.c

## Purpose
Ensures incompatible function-type casts trigger diagnostics without confusing inlining and optimization around old-style and prototype declarations.

## Important APIs/Data Structures
Defined functions: `bar`. `foo1`, old-style `foo2`, and `str_t` form the core API surface because the test compares direct calls against multiple incompatible function-pointer views.

## Control Flow
Almost all work happens inside one function that enumerates cast expressions line by line. GCC walks each expression independently, so the file behaves as a diagnostic checklist rather than a runtime algorithm.

## Dependencies
Primary DejaGnu controls: `dg-do compile, dg-options "-std=gnu17 -O3", dg-warning "8:non-compatible|abort", dg-warning "non-compatible|abort", dg-bogus "non-compatible|abort"`.

## Integration Points
Integrates with the C front end's parser, type checker, constant-expression evaluator, and warning/error emission paths. The file's inline `dg-error`, `dg-warning`, or `dg-bogus` directives are the contract with the testsuite harness.

## Risks
The risk area is diagnostic precision: GCC has to distinguish hard constraints, pedantic-only extensions, qualifier loss, and size-mismatch warnings without collapsing them into generic cast failures.

## Test/Build Signals
Compile-only test. Key options: `dg-options "-std=gnu17 -O3"`.
