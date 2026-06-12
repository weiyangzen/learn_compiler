# Research: sources/cmake/Tests/RunCMake/while/CMakeLists.txt

## Purpose
This file is the local CMake entry point for RunCMake `while()` and `CMP0130` coverage. It declares the targets, tests, policies, or generator-specific settings that make the directory executable under CMake/CTest.

## Important APIs/Data Structures
- Core CMake commands: `cmake_minimum_required`, `project`, `include`.
- Key variables/properties: `VERSION`, `NONE`.
- The main data structure is the ordered argument list passed into the invoked commands; this matters for generator expressions, result variables, and policy toggles.

## Control Flow
Execution is top-down: it starts with `cmake_minimum_required()`, then `project()`, then continues through `include()`.

## Dependencies
- Included CMake modules/fragments: `${RunCMake_TEST}.cmake`.
- Local file dependencies visible from the same subset: `CMP0130-NEW-result.txt`, `CMP0130-NEW-stderr.txt`, `CMP0130-NEW.cmake`, `CMP0130-OLD-stderr.txt`, `CMP0130-OLD-stdout.txt`, `CMP0130-OLD.cmake`.

## Integration Points
- The file is consumed indirectly by a RunCMake case script through `SOURCES`, `include()`, or generator-time inspection.
- Closest same-subset handoff points: `CMP0130-NEW-result.txt`, `CMP0130-NEW-stderr.txt`, `CMP0130-NEW.cmake`, `CMP0130-OLD-stderr.txt`, `CMP0130-OLD-stdout.txt`, `CMP0130-OLD.cmake`.
- At the suite level, it contributes to RunCMake `while()` and `CMP0130` coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- Generation/build success is a key signal because the file declares concrete targets and target properties.
