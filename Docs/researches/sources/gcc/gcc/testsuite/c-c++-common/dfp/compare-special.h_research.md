# Research: sources/gcc/gcc/testsuite/c-c++-common/dfp/compare-special.h

## Purpose
This header is a decimal floating point test scaffold that parameterizes shared compare or runtime checks across width-specific drivers. Top-of-file commentary says: Basic test of runtime relational comparisons using NaNs and infinities.

## Important APIs/Data Structures
Primary builtins/operators under test are __builtin_abort, __builtin_nan, __builtin_inf. Declared test entrypoints include test_compares. Key macros defined locally are PASTE2, PASTE, FAILURE, DTYPE, SUFFIX, SUFFIX2.

## Control Flow
The test first brings in <stdlib.h>, "dfp-dbg.h", which may seed macros, warnings, or nested fixtures before the main assertions run. Conditional preprocessing drives the main decision points through expressions such as DBG, WIDTH, WIDTH == 32, WIDTH == 64, plus 2 more. Failure is mostly encoded by deliberately triggering `#error` or `#warning` when the compiler reaches a forbidden branch. Where the case runs, control flows into runtime assertions or abort paths so a miscompile becomes an execution failure instead of a silent preprocess mismatch. Executable logic is concentrated in test_compares, which keeps the source minimal and makes each statement correspond to one expectation.

## Dependencies
Direct include dependencies are <stdlib.h>, "dfp-dbg.h". DFP cases also depend on front-end support for `_Decimal32`, `_Decimal64`, or `_Decimal128`, and on the shared helper headers in the same folder.

## Integration Points
This case sits in `c-c++-common`, meaning the same source form is intended to exercise behavior shared between GCC's C-family front ends. Its nearby headers or fixture files are not generic libraries; they are part of the reproducer and must stay in sync with the including test's expectations. The source is coupled directly to builtin recognition in the parser or preprocessor, so any rename, gating change, or standard-mode tweak can flip the outcome.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Local fixture coupling is high: renaming headers, changing relative paths, or altering a helper macro can invalidate the reproducer without any compiler regression. It also depends on exact token expansion semantics, making it vulnerable to off-by-one line tracking or remapping changes. Decimal floating point support is target- and runtime-sensitive, so unsupported configurations can fail for environmental reasons rather than logic bugs.

## Test/Build Signals
This file is validated indirectly by whichever driver includes or preprocesses it; a failure usually appears as a missing macro effect, an unexpected warning, or a changed parse result in the parent test.
