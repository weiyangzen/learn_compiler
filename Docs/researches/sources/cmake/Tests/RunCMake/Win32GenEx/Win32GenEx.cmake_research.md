# Research: sources/cmake/Tests/RunCMake/Win32GenEx/Win32GenEx.cmake

## Purpose
Core scenario file for the Win32 generator-expression test. It toggles the target between console and Win32-subsystem executable modes based on configuration.

## Important APIs/Data Structures
Uses `enable_language(C)`, `add_executable`, `set_target_properties` with `WIN32_EXECUTABLE $<CONFIG:Release>`, and `target_compile_definitions` with a matching configuration-sensitive generator expression.

## Control Flow
The file declares a single target and applies two parallel config-dependent properties: Release enables the Win32 subsystem and defines `USE_WIN32_MAIN`, while non-Release builds keep the normal `main` entry point.

## Dependencies
Depends on `main.c` having both entry-point variants and on generator-expression support inside target properties and compile definitions.

## Integration Points
Included through the directory CMakeLists and exercised by `RunCMakeTest.cmake` across Debug/Release builds.

## Risks
If the property and compile definition get out of sync, one configuration will compile the wrong entry point for the subsystem mode and fail to link.

## Test/Build Signals
A Release build should compile with `USE_WIN32_MAIN`; a Debug build should not. The absence of linker errors is the practical signal the test watches.
