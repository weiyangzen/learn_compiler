# Research: sources/gcc/gcc/testsuite/gcc.dg/sinhatanh-3.c

## Purpose
There should be calls to sinh, cosh and atanh. Verifies Ofast simplifications involving sinh and atanh while keeping stressed boundary cases correct.

## Important APIs/Data Structures
Defined functions: sinhatanh_, coshatanh_, sinhatanhf_, coshatanhf_, sinhatanhl_, coshatanhl_.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration with the testsuite includes a post-build phase where `dg-final` checks compiler dumps or harness-produced execution results.

## Risks
The source records a previously fragile optimization or front-end corner case that could regress without obvious symptoms elsewhere.

## Test/Build Signals
dg-do expects `compile`. Key options: `-Ofast -fmath-errno -fdump-tree-optimized`. Observed test signals include `scan-tree-dump`.
