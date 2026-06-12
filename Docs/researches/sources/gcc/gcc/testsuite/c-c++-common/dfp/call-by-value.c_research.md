# Research: sources/gcc/gcc/testsuite/c-c++-common/dfp/call-by-value.c

## Purpose
This file is a decimal floating point testsuite case that exercises runtime or compile-time behavior for GCC's DFP front-end support. Top-of-file commentary says: C99 6.9.1(9) Function definitions; parameter has automatic storage.

## Important APIs/Data Structures
Declared test entrypoints include foo32, foo64, foo128, main.

## Control Flow
The test first brings in "dfp-dbg.h", which may seed macros, warnings, or nested fixtures before the main assertions run. Where the case runs, control flows into runtime assertions or abort paths so a miscompile becomes an execution failure instead of a silent preprocess mismatch. Executable logic is concentrated in foo32, foo64, foo128, main, which keeps the source minimal and makes each statement correspond to one expectation.

## Dependencies
Direct include dependencies are "dfp-dbg.h". DFP cases also depend on front-end support for `_Decimal32`, `_Decimal64`, or `_Decimal128`, and on the shared helper headers in the same folder.

## Integration Points
This case sits in `c-c++-common`, meaning the same source form is intended to exercise behavior shared between GCC's C-family front ends. Its nearby headers or fixture files are not generic libraries; they are part of the reproducer and must stay in sync with the including test's expectations.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Local fixture coupling is high: renaming headers, changing relative paths, or altering a helper macro can invalidate the reproducer without any compiler regression. Decimal floating point support is target- and runtime-sensitive, so unsupported configurations can fail for environmental reasons rather than logic bugs.

## Test/Build Signals
This file is validated indirectly by whichever driver includes or preprocesses it; a failure usually appears as a missing macro effect, an unexpected warning, or a changed parse result in the parent test.
