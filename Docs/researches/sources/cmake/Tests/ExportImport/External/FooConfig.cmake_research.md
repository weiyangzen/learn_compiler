# Research: sources/cmake/Tests/ExportImport/External/FooConfig.cmake

## Purpose
Implements a CMake helper script for CMake-side test orchestration in the `External` test case.

## Important APIs/Data Structures
- `if()`
- `add_library()`
- `endif()`
- target `Foo::Foo` (interface)

## Control Flow
Configuration proceeds through `if()`, `add_library()`, `endif()`with control decisions around `if()`and culminates in target declarations that encode the expected compile/link graph.

## Dependencies
- No explicit dependencies are declared inside this file; most coupling is imposed by the surrounding test harness.

## Integration Points
- Integration is indirect: the test harness picks this file up by path rather than through a rich internal API.

## Risks
- The artifact is intentionally tiny, which is good for isolation but means failures often reflect surrounding CMake wiring rather than the file itself.

## Test/Build Signals
- Declares 1 target(s), which is the main build-time assertion surface.
