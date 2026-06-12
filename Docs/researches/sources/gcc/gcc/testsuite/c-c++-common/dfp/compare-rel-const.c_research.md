# Research: sources/gcc/gcc/testsuite/c-c++-common/dfp/compare-rel-const.c

## Purpose
This file is a decimal floating point testsuite case that exercises runtime or compile-time behavior for GCC's DFP front-end support. Top-of-file commentary says: C99 6.5.8 Relational operators.

## Important APIs/Data Structures
Primary builtins/operators under test are __builtin_isless, __builtin_isgreaterequal, __builtin_islessequal, __builtin_isgreater, __builtin_nand64, __builtin_islessgreater, __builtin_isunordered, __builtin_nand32. Declared test entrypoints include main.

## Control Flow
Executable logic is concentrated in main, which keeps the source minimal and makes each statement correspond to one expectation.

## Dependencies
DFP cases also depend on front-end support for `_Decimal32`, `_Decimal64`, or `_Decimal128`, and on the shared helper headers in the same folder.

## Integration Points
This case sits in `c-c++-common`, meaning the same source form is intended to exercise behavior shared between GCC's C-family front ends. The source is coupled directly to builtin recognition in the parser or preprocessor, so any rename, gating change, or standard-mode tweak can flip the outcome.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Decimal floating point support is target- and runtime-sensitive, so unsupported configurations can fail for environmental reasons rather than logic bugs.

## Test/Build Signals
This file is validated indirectly by whichever driver includes or preprocesses it; a failure usually appears as a missing macro effect, an unexpected warning, or a changed parse result in the parent test.
