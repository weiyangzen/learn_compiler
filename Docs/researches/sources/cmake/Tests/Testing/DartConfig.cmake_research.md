# Research: sources/cmake/Tests/Testing/DartConfig.cmake

## Purpose
This file is a CMake configuration fragment for CTest registration and Dart config coverage. It contributes one part of the test matrix by declaring a project, helper macro, or validation step.

## Important APIs/Data Structures
- Core CMake commands: `set`.
- Key variables/properties: `NIGHTLY_START_TIME`, `DROP_SITE`, `DROP_LOCATION`, `DROP_SITE_USER`, `DROP_SITE_PASSWORD`, `TRIGGER_SITE`, `NIGHLY_START_TIME`, `EST`.
- The main data structure is the ordered argument list passed into the invoked commands; this matters for generator expressions, result variables, and policy toggles.

## Control Flow
Execution is top-down: it starts with `set()`, then `set()`, then continues through `set()`, `set()`, `set()`, `set()`.

## Dependencies
- Local file dependencies visible from the same subset: `CMakeLists.txt`, `testing.cxx`.

## Integration Points
- The file integrates through the sibling `CMakeLists.txt` or `.cmake` harness that builds or validates it as part of the test suite.
- Closest same-subset handoff points: `CMakeLists.txt`, `testing.cxx`.
- At the suite level, it contributes to CTest registration and Dart config coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- The relevant signal is whether CMake accepts the script and whether parent harness logic observes the expected side effects.
