# Research: sources/cmake/Tests/RunCMake/Emscripten/C-WHOLE_ARCHIVE.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite for Emscripten platform behavior, try_run/enable_language handling, and linker feature mapping. Representative cases: ${case}, ${case}-build, ${test}-${subtest}-build, C-enable, C-WHOLE_ARCHIVE, C-CheckTypeSize.

## Important APIs/Data Structures
- Key CMake commands: `enable_language`, `add_library`, `set_property`, `target_compile_definitions`, `target_link_libraries`, `target_link_options`, `add_executable`.
- Embedded file/fixture references: `base.c`, `unref.c`, `lib.c`, `main.c`, `circular1.c`, `circular2.c`, `main_circular.c`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Touches sibling fixtures or expected-output files: `base.c`, `unref.c`, `lib.c`, `main.c`, `circular1.c`, `circular2.c`, `main_circular.c`.
- Depends on suite-level command patterns such as `set`, `target_link_libraries`, `enable_language`, `add_library`, `message`, `add_executable`.

## Integration Points
- Lives under the `Emscripten` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Local fixture references (base.c, unref.c, lib.c, main.c) show which generated or source artifacts the test expects to exist.
