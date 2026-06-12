# Research: sources/cmake/Tests/CMakeOnly/CheckStructHasMember/cm_cshm.hxx

## Purpose
This header is a probe fixture. It declares just enough types or functions for CMake's compile-time detection modules to test positive and negative symbol/member cases.

## Important APIs/Data Structures
Declared probe types: `non_existent_class`, `class_with_non_existent_members`, `class_with_member`.

## Control Flow
There is no runtime control flow here. The file participates in compile-time control flow by changing whether detection checks can instantiate, reference, or access specific declarations.

## Dependencies
This file has no deep local dependency graph; it relies primarily on the surrounding CMake test harness and standard toolchain behavior.

## Integration Points
The header is included by detection checks or tiny fixture programs; its declarations directly determine whether those checks report success or failure.

## Risks
These declarations are intentionally minimal, so tests that include them rely on absence as much as presence; adding members or definitions would change the expected probe results.

## Test/Build Signals
The file is validated indirectly through try-compile style include/symbol/member detection.
