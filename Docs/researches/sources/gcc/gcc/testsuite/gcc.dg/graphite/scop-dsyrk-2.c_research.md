# Research: sources/gcc/gcc/testsuite/gcc.dg/graphite/scop-dsyrk-2.c

## Purpose
SCoP discovery test for Graphite: `scop-dsyrk-2.c` encodes loop nests and array accesses that should be recognized, rejected, or counted in a specific way by the polyhedral pass.

## Important APIs/Data Structures
- Key entry points/functions: `dsyrk`.
- Important data shapes: `int32_t`, `int64_t`.
- Notable macros/constants: `NMAX`, `MEASURE_TIME`.

## Control Flow
The file is organized around `dsyrk`. It uses 3 loop construct(s) to build a minimal reproducer. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-require-effective-target size32plus `, `dg-additional-options "-fno-thread-jumps" `, `dg-final { scan-tree-dump-times "number of SCoPs: 1" 1 "graphite" `.
- Integration point is the Graphite pipeline: options and final scan directives bind this source to SCoP detection, scheduling, interchange, blocking, or runtime validation after polyhedral transformation.

## Risks
- Portability risk is explicit: target gating, skip/xfail rules, or effective-target requirements mean the test only makes sense under certain architectures or runtime capabilities.
- Expectation brittleness is tied to dump/assembler scanning; benign optimizer wording changes or pass pipeline shifts can break the test without a semantic regression.
- Graphite tests are especially sensitive to loop canonicalization, dependence analysis precision, and whether a loop nest is recognized as a legal SCoP on a given build configuration.

## Test/Build Signals
- Harness directives found: `dg-require-effective-target size32plus `, `dg-additional-options "-fno-thread-jumps" `, `dg-final { scan-tree-dump-times "number of SCoPs: 1" 1 "graphite" `.
- Size signal: 26 source line(s), 1 named function definition(s), 3 loop(s), 0 conditional(s).
