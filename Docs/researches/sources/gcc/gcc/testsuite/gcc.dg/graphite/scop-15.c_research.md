# Research: sources/gcc/gcc/testsuite/gcc.dg/graphite/scop-15.c

## Purpose
SCoP discovery test for Graphite: `scop-15.c` encodes loop nests and array accesses that should be recognized, rejected, or counted in a specific way by the polyhedral pass.

## Important APIs/Data Structures
- Key entry points/functions: `longest_match`.
- Important data shapes: `uch`, `ush`, `IPos`.
- Notable macros/constants: `EXTERN`, `WSIZE`, `MIN_MATCH`, `MAX_MATCH`, `MIN_LOOKAHEAD`, `MAX_DIST`, `near`, `NIL`, and 1 more.

## Control Flow
The file is organized around `longest_match`. It uses 2 loop construct(s), 4 conditional construct(s) to build a minimal reproducer. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-final { scan-tree-dump-times "number of SCoPs: 0" 1 "graphite"`.
- Integration point is the Graphite pipeline: options and final scan directives bind this source to SCoP detection, scheduling, interchange, blocking, or runtime validation after polyhedral transformation.

## Risks
- Expectation brittleness is tied to dump/assembler scanning; benign optimizer wording changes or pass pipeline shifts can break the test without a semantic regression.
- Graphite tests are especially sensitive to loop canonicalization, dependence analysis precision, and whether a loop nest is recognized as a legal SCoP on a given build configuration.

## Test/Build Signals
- Harness directives found: `dg-final { scan-tree-dump-times "number of SCoPs: 0" 1 "graphite"`.
- Size signal: 50 source line(s), 1 named function definition(s), 2 loop(s), 4 conditional(s).
