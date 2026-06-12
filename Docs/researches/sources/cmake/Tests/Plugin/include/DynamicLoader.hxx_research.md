# Research: sources/cmake/Tests/Plugin/include/DynamicLoader.hxx

## Purpose
Declares shared interfaces for the surrounding test, including `DynamicLoader`.

## Important APIs/Data Structures
- Declared types: `DynamicLoader` (class)
- Included headers/modules: `string`, `dl.h`, `windows.h`, `AvailabilityMacros.h`, `mach-o/dyld.h`, `be/kernel/image.h`
- Macros defined locally: `DynamicLoader_hxx`
- Notable compile-time symbols referenced: `HMODULE`, `MAC_OS_X_VERSION_MAX_ALLOWED`

## Control Flow
- Preprocessor branches are part of the control surface, enabling the test to fail or change behavior based on definitions supplied by CMake.

## Dependencies
- Direct code dependencies: `string`, `dl.h`, `windows.h`, `AvailabilityMacros.h`, `mach-o/dyld.h`, `be/kernel/image.h`

## Integration Points
- Integrated via a nearby `CMakeLists.txt` target declaration; the surrounding test decides whether this file is compiled, linked, executed, or merely scanned by generator logic.

## Risks
- Because these are mostly harness inputs, regressions often appear as build-system mismatches rather than defects visible from reading the source alone.

## Test/Build Signals
- Compilation/link success under the flags chosen by the surrounding CMake test is the primary build signal.
