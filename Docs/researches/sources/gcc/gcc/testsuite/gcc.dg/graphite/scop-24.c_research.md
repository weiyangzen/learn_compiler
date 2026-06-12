# Research: sources/gcc/gcc/testsuite/gcc.dg/graphite/scop-24.c

## Purpose
SCoP discovery test for Graphite: `scop-24.c` encodes loop nests and array accesses that should be recognized, rejected, or counted in a specific way by the polyhedral pass.

## Important APIs/Data Structures
- Key entry points/functions: `plot_phi`.
- Important data shapes: `_IO_FILE`, `FILE`, `real`.
- Compiler builtins under test: `__builtin_fabs`, `__builtin_fprintf`.

## Control Flow
The file is organized around `plot_phi`. It uses 2 loop construct(s), 2 conditional construct(s) to build a minimal reproducer. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-do compile `, `dg-options "-Ofast -floop-nest-optimize" `.
- Integration point is the Graphite pipeline: options and final scan directives bind this source to SCoP detection, scheduling, interchange, blocking, or runtime validation after polyhedral transformation.

## Risks
- Graphite tests are especially sensitive to loop canonicalization, dependence analysis precision, and whether a loop nest is recognized as a legal SCoP on a given build configuration.

## Test/Build Signals
- Harness directives found: `dg-do compile `, `dg-options "-Ofast -floop-nest-optimize" `.
- Size signal: 29 source line(s), 1 named function definition(s), 2 loop(s), 2 conditional(s).
- Builtin signal: `__builtin_fabs`, `__builtin_fprintf` appears directly in the source, so the test reaches specific frontend or expansion hooks.
