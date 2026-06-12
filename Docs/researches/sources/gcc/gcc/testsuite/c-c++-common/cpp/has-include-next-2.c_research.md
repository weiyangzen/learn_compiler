# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/has-include-next-2.c

## Purpose
This file checks feature-test operators such as `__has_builtin`, `__has_include`, or `__has_include_next`, with GCC-specific expectations encoded in dg directives. It is tagged to guard regression case(s) preprocessor/80755. Top-of-file commentary says: PR preprocessor/80755 { dg-do preprocess } { dg-additional-options "-idirafter $srcdir/c-c++-common/cpp/has-include-next-2-dir" } The harness directives request do preprocess, additional-options "-idirafter $srcdir/c-c++-common/cpp/has-include-next-2-dir".

## Important APIs/Data Structures
The file is mostly declarative; the important fixtures are literal inputs such as <has-include-next-2.h>.

## Control Flow
The test first brings in <has-include-next-2.h>, which may seed macros, warnings, or nested fixtures before the main assertions run.

## Dependencies
Direct include dependencies are <has-include-next-2.h>. It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Its nearby headers or fixture files are not generic libraries; they are part of the reproducer and must stay in sync with the including test's expectations.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Local fixture coupling is high: renaming headers, changing relative paths, or altering a helper macro can invalidate the reproducer without any compiler regression.

## Test/Build Signals
Primary harness signals are do preprocess, additional-options "-idirafter $srcdir/c-c++-common/cpp/has-include-next-2-dir". Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output. Its continued presence in the testsuite is itself a regression signal that the original bug stays fixed.
