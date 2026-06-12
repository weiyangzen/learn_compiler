# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/pragma-system-header-2.h

## Purpose
This file verifies preprocessor diagnostic pragmas and location tracking, ensuring push/pop state and source coordinates remain consistent.

## Important APIs/Data Structures
Relevant pragma payloads include GCC warning "this warning should not be output (2)".

## Control Flow
The test first brings in "pragma-system-header-1.h", which may seed macros, warnings, or nested fixtures before the main assertions run.

## Dependencies
Direct include dependencies are "pragma-system-header-1.h".

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Its nearby headers or fixture files are not generic libraries; they are part of the reproducer and must stay in sync with the including test's expectations.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Local fixture coupling is high: renaming headers, changing relative paths, or altering a helper macro can invalidate the reproducer without any compiler regression.

## Test/Build Signals
This file is validated indirectly by whichever driver includes or preprocesses it; a failure usually appears as a missing macro effect, an unexpected warning, or a changed parse result in the parent test.
