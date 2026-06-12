# Research: sources/cmake/Tests/RunCMake/FetchContent_find_package/PreserveEmptyArgs.cmake

## Purpose
This CMake script is a `FetchContent_find_package` test input or helper. It drives one focused behavior in the RunCMake suite, with the filename `PreserveEmptyArgs.cmake` identifying the scenario under test and the file content providing the concrete commands or policy settings that trigger the expected output.

## Important APIs/Data Structures
Important interfaces come from the commands present in the file: `cmake_policy`, `include`, `set`, `FetchContent_Declare`, `FetchContent_Populate`. Data is mainly carried through normal CMake variables, cache definitions, directory properties, package properties, or FetchContent metadata depending on the scenario.

## Control Flow
Control flow is linear and declarative: CMake reads the script top to bottom, applies variable setup, then executes the key commands that either succeed, emit diagnostics, or populate state for later verification. In this file, the operative content is: cmake_policy(SET CMP0169 OLD) include(FetchContent) set(FETCHCONTENT_QUIET OFF) FetchContent_Declare( t1 DOWNLOAD_COMMAND ${CMAKE_COMMAND} -P ${CMAKE_CURRENT_LIST_DIR}/countArgs.cmake before "" after ) FetchContent_Populate(t1)

## Dependencies
Dependencies visible in the listed subset are `FetchContent`, `FetchContent_Declare`. The script also depends on the surrounding RunCMake harness to execute it, compare outputs, and select any `-stdout`, `-stderr`, or `-result` companions.

## Integration Points
Integration points within the allowed subset are `sources/cmake/Tests/RunCMake/FetchContent_find_package/PreserveEmptyArgs-stdout.txt`. When this file is a helper rather than the primary test case, the neighboring driver scripts in `sources/cmake/Tests/RunCMake/FetchContent_find_package` import or execute it to shape a larger scenario.

## Risks
Risk centers on brittle expectation coupling: even small wording changes in CMake diagnostics, package resolution order, policy defaults, or generated paths can invalidate the scenario. Relative paths and variable inheritance are also easy sources of false failures in RunCMake tests.

## Test/Build Signals
Test/build signals come from whether the RunCMake harness expects success, failure, stdout text, stderr text, or a result code for `PreserveEmptyArgs`. If the file configures a nested project, the build signal is the successful configure or build of that nested fixture rather than standalone execution.
