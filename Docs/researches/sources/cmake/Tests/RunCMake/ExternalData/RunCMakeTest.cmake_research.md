# Research: sources/cmake/Tests/RunCMake/ExternalData/RunCMakeTest.cmake

## Purpose
Acts as the suite driver that sequences configure/build/test cases and sets `RunCMake_*` harness variables. RunCMake suite for the ExternalData module, argument expansion, object-store lookup, link modes, and error reporting. Representative cases: ${test}, BadAlgoMap1, BadAlgoMap2, BadArguments, BadCustom1, BadCustom2.

## Important APIs/Data Structures
- Helper entry points: `run_externaldata_local`, `run_externaldata_local_link_mode`.
- Key CMake commands: `include`, `function`, `run_cmake_command`, `endfunction`, `string`, `run_externaldata_local`, `run_cmake`, `run_externaldata_local_link_mode`.
- Embedded file/fixture references: `-output.txt`, `/CMakeLists.txt`, `/../../../Modules/ExternalData.cmake`.

## Control Flow
Control flow is organized around helper functions/macros that wrap repeated harness setup before invoking case-specific actions. The file hands off work to the `RunCMake` helper layer, which captures configure/build/test streams for golden-file comparison.

## Dependencies
- Includes/modules: `RunCMake`.
- Touches sibling fixtures or expected-output files: `-output.txt`, `/CMakeLists.txt`, `/../../../Modules/ExternalData.cmake`.
- Depends on suite-level command patterns such as `set`, `include`, `message`, `run_cmake`, `ExternalData_Expand_Arguments`, `if`.

## Integration Points
- Lives under the `ExternalData` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Driver files are high leverage: a small variable or cleanup mistake can invalidate many cases or hide suite-wide regressions.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Explicit build/test execution is present through `run_cmake_command(...)`, so the file participates in post-configure verification rather than configure-only coverage.
- Local fixture references (-output.txt, /CMakeLists.txt, /../../../Modules/ExternalData.cmake) show which generated or source artifacts the test expects to exist.
