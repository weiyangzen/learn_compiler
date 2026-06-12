# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-math-5.c

## Purpose
Checks that GCC does not fold complex transcendental builtins at compile time when NaNs, infinities, overflow, underflow, or other problematic inputs are involved.

## Important APIs/Data Structures
`TESTIT` and `TESTIT2` emit calls to complex unary and binary builtins in float, double, and long double forms. `bar()` enumerates problematic cases for `csqrt`, `cexp`, and `cpow`. The real oracle is a set of `scan-tree-dump-times` directives that count surviving builtin calls.

## Control Flow
`bar` issues all the calls that should remain visible in the `original` tree dump. The final DejaGnu directives assert exact counts for `csqrt*`, `cexp*`, and `cpow*`.

## Dependencies
The file depends on `-fdump-tree-original`, infinity support, complex builtin spellings, and the DejaGnu dump-scanning machinery.

## Integration Points
This is the complex-number counterpart of `builtin-math-2.c`: a negative folding regression that protects GCC from over-eager compile-time evaluation of problematic cases.

## Risks
The test is syntactic and count-based, so it is vulnerable to internal refactoring that changes dump appearance without changing semantics. It also assumes the enumerated problematic cases are enough to keep folding blocked.

## Test/Build Signals
`dg-do compile` means only compilation and dump inspection are required. Success depends on the final `scan-tree-dump-times` counts matching exactly.
