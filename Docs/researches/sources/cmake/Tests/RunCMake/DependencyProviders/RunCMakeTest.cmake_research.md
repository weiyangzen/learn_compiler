# Research: sources/cmake/Tests/RunCMake/DependencyProviders/RunCMakeTest.cmake

## Purpose
Acts as the suite driver that sequences configure/build/test cases and sets `RunCMake_*` harness variables. RunCMake suite for cmake_language(SET_DEPENDENCY_PROVIDER), provider forwarding, and find_package/FetchContent interception. Representative cases: BeforeProject, AfterProject, ProjectIncludeBefore, ProjectIncludeAfter, ToolchainFile, NoCommand.

## Important APIs/Data Structures
- Key CMake commands: `include`, `run_cmake_with_options`.
- Embedded file/fixture references: `set_provider.cmake`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario. The file hands off work to the `RunCMake` helper layer, which captures configure/build/test streams for golden-file comparison.

## Dependencies
- Includes/modules: `RunCMake`.
- Touches sibling fixtures or expected-output files: `set_provider.cmake`.
- Depends on suite-level command patterns such as `message`, `run_cmake_with_options`, `include`, `macro`, `endmacro`, `find_package`.

## Integration Points
- Lives under the `DependencyProviders` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Driver files are high leverage: a small variable or cleanup mistake can invalidate many cases or hide suite-wide regressions.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- The file is exercised directly by the `RunCMake` harness during configure-time testing.
- Local fixture references (set_provider.cmake) show which generated or source artifacts the test expects to exist.
