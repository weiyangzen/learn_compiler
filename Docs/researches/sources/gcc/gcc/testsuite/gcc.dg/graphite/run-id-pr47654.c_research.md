# Research: sources/gcc/gcc/testsuite/gcc.dg/graphite/run-id-pr47654.c

## Purpose
Runtime Graphite regression that executes transformed loop code from `run-id-pr47654.c` and checks that optimization preserves observable results.

## Important APIs/Data Structures
- Key entry points/functions: `__attribute__`, `main`.
- Compiler builtins under test: `__builtin_abort`.

## Control Flow
The file is organized around `__attribute__`, `main`. It uses 4 loop construct(s), 1 conditional construct(s) to build a minimal reproducer. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-options "-O -floop-strip-mine" `.
- Integration point is the Graphite pipeline: options and final scan directives bind this source to SCoP detection, scheduling, interchange, blocking, or runtime validation after polyhedral transformation.

## Risks
- Graphite tests are especially sensitive to loop canonicalization, dependence analysis precision, and whether a loop nest is recognized as a legal SCoP on a given build configuration.

## Test/Build Signals
- Harness directives found: `dg-options "-O -floop-strip-mine" `.
- Size signal: 24 source line(s), 2 named function definition(s), 4 loop(s), 1 conditional(s).
- Builtin signal: `__builtin_abort` appears directly in the source, so the test reaches specific frontend or expansion hooks.
