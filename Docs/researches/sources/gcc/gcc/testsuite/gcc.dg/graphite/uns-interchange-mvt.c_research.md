# Research: sources/gcc/gcc/testsuite/gcc.dg/graphite/uns-interchange-mvt.c

## Purpose
Graphite loop-transformation test for `uns-interchange-mvt.c`, focused on scheduling changes such as blocking or interchange under the unrolling-and-scheduling pipeline.

## Important APIs/Data Structures
- Key entry points/functions: `__attribute__`, `main`.
- Notable macros/constants: `DEBUG`, `NMAX`.

## Control Flow
The file is organized around `__attribute__`, `main`. It uses 7 loop construct(s), 3 conditional construct(s), 2 `abort` path(s) to build a minimal reproducer. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- Included headers/modules: `stdio.h`.
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-require-effective-target size32plus `, `dg-final { scan-tree-dump "tiled by" "graphite" `.
- Integration point is the Graphite pipeline: options and final scan directives bind this source to SCoP detection, scheduling, interchange, blocking, or runtime validation after polyhedral transformation.

## Risks
- Portability risk is explicit: target gating, skip/xfail rules, or effective-target requirements mean the test only makes sense under certain architectures or runtime capabilities.
- Expectation brittleness is tied to dump/assembler scanning; benign optimizer wording changes or pass pipeline shifts can break the test without a semantic regression.
- Graphite tests are especially sensitive to loop canonicalization, dependence analysis precision, and whether a loop nest is recognized as a legal SCoP on a given build configuration.

## Test/Build Signals
- Harness directives found: `dg-require-effective-target size32plus `, `dg-final { scan-tree-dump "tiled by" "graphite" `.
- Size signal: 62 source line(s), 2 named function definition(s), 7 loop(s), 3 conditional(s).
- Runtime oracle signal: 0 assert call(s) and 2 abort path(s) are present, indicating executable self-checks rather than pure compile-only coverage.
