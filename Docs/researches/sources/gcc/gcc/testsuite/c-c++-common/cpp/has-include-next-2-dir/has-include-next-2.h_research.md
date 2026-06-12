# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/has-include-next-2-dir/has-include-next-2.h

## Purpose
This file checks feature-test operators such as `__has_builtin`, `__has_include`, or `__has_include_next`, with GCC-specific expectations encoded in dg directives. Top-of-file commentary says: This formerly led to an ICE when the current directory was the last one in the path.

## Important APIs/Data Structures
Primary builtins/operators under test are __has_include_next.

## Control Flow
Conditional preprocessing drives the main decision points through expressions such as __has_include_next(<whatever>).

## Dependencies
The only external dependency is the GCC testsuite harness plus whatever front-end feature the raw source is intended to exercise.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. The source is coupled directly to builtin recognition in the parser or preprocessor, so any rename, gating change, or standard-mode tweak can flip the outcome.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior.

## Test/Build Signals
This file is validated indirectly by whichever driver includes or preprocesses it; a failure usually appears as a missing macro effect, an unexpected warning, or a changed parse result in the parent test.
