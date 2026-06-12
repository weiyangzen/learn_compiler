# Research: sources/cmake/Tests/RunCMake/ExportWithoutLanguage/RunCMakeTest.cmake

## Purpose
Acts as the suite driver that sequences configure/build/test cases and sets `RunCMake_*` harness variables. RunCMake regression covering export logic in projects that do not enable a build language. Representative cases: NoLanguage.

## Important APIs/Data Structures
- Key CMake commands: `include`, `run_cmake`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario. The file hands off work to the `RunCMake` helper layer, which captures configure/build/test streams for golden-file comparison.

## Dependencies
- Includes/modules: `RunCMake`.
- Depends on suite-level command patterns such as `include`, `cmake_minimum_required`, `project`, `add_library`, `export`, `run_cmake`.

## Integration Points
- Lives under the `ExportWithoutLanguage` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Driver files are high leverage: a small variable or cleanup mistake can invalidate many cases or hide suite-wide regressions.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- The file is exercised directly by the `RunCMake` harness during configure-time testing.
