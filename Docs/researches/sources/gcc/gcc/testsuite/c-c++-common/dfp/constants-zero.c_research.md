# Research: sources/gcc/gcc/testsuite/c-c++-common/dfp/constants-zero.c

## Purpose
This file is a decimal floating point testsuite case that exercises runtime or compile-time behavior for GCC's DFP front-end support. Top-of-file commentary says: { dg-options "-O0" } Decimal float values can have significant trailing zeroes. The harness directives request options "-O0".

## Important APIs/Data Structures
Declared test entrypoints include compare32, compare64, compare128, dpd_tests. Named aggregates used as data fixtures are union U32, union U64, union U128.

## Control Flow
The test first brings in "dfp-dbg.h", which may seed macros, warnings, or nested fixtures before the main assertions run. Where the case runs, control flows into runtime assertions or abort paths so a miscompile becomes an execution failure instead of a silent preprocess mismatch. Executable logic is concentrated in compare32, compare64, compare128, dpd_tests, which keeps the source minimal and makes each statement correspond to one expectation.

## Dependencies
Direct include dependencies are "dfp-dbg.h". It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics. DFP cases also depend on front-end support for `_Decimal32`, `_Decimal64`, or `_Decimal128`, and on the shared helper headers in the same folder.

## Integration Points
This case sits in `c-c++-common`, meaning the same source form is intended to exercise behavior shared between GCC's C-family front ends. Its nearby headers or fixture files are not generic libraries; they are part of the reproducer and must stay in sync with the including test's expectations.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Local fixture coupling is high: renaming headers, changing relative paths, or altering a helper macro can invalidate the reproducer without any compiler regression. Decimal floating point support is target- and runtime-sensitive, so unsupported configurations can fail for environmental reasons rather than logic bugs.

## Test/Build Signals
Primary harness signals are options "-O0".
