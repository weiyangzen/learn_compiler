# Research: sources/cmake/Tests/RunCMake/Cppcheck/CXX.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake regression suite for CMAKE_<LANG>_CPPCHECK and per-target/static-analysis launch behavior. Representative cases: ${lang}, ${lang}-Build.

## Important APIs/Data Structures
- Key CMake commands: `enable_language`, `set`, `add_executable`.
- Important state variables: `CMAKE_CXX_CPPCHECK`.
- Embedded file/fixture references: `main.cxx`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Touches sibling fixtures or expected-output files: `main.cxx`.
- Depends on suite-level command patterns such as `set`, `run_cppcheck`, `include`, `file`, `cmake_minimum_required`, `project`.

## Integration Points
- Mentioned by sibling files in the same suite, especially `sources/cmake/Tests/RunCMake/Cppcheck/CXX-launch.cmake`.
- Lives under the `Cppcheck` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Local fixture references (main.cxx) show which generated or source artifacts the test expects to exist.
