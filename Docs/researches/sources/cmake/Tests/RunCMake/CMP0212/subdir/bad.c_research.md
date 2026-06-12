# Research: sources/cmake/Tests/RunCMake/CMP0212/subdir/bad.c

## Purpose
This C source is intentionally invalid input. The surrounding CMake policy test uses it to force a compile or source-resolution failure and confirm that the policy selects the expected diagnostic path.

## Important APIs/Data Structures
The important preprocessor construct is `#error`, which guarantees compilation failure before code generation.

## Control Flow
Compilation stops immediately in the preprocessing stage because `#error` aborts the translation unit before normal control flow exists.

## Dependencies
This file depends on the compiler and language enablement chosen by the surrounding CMake case.

## Integration Points
The file is compiled only through the surrounding CMake targets; it does not integrate with the wider project outside this policy test directory.

## Risks
The test is tightly coupled to the current semantics of the named policy, so upstream policy churn can invalidate the report quickly. The source intentionally fails to compile, so accidental reuse outside the test context would break any normal build target.

## Test/Build Signals
The expected signal is a compiler failure attributable to this translation unit, which the surrounding fixtures should capture on stderr and/or in the build result code.
