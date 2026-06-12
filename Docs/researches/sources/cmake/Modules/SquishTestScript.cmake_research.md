# Research: sources/cmake/Modules/SquishTestScript.cmake

## Purpose
- Acts as the internal CMake-side orchestrator for Squish GUI test execution by wiring environment variables, optional hooks, and version-specific launcher scripts.

## Important APIs/Data Structures
- External tools or commands referenced: `${squish_pre_command}`, `${squish_module_dir}/Squish4RunTestCase.bat`, `${squish_module_dir}/Squish4RunTestCase.sh`, `${squish_module_dir}/SquishRunTestCase.bat`, `${squish_module_dir}/SquishRunTestCase.sh`, `${squish_post_command}`.

## Control Flow
- The script emits status diagnostics, applies requested environment-variable overrides, optionally runs a pre-command, dispatches either the Squish 4 or modern launcher script depending on `squish_version`, optionally runs a post-command, and fails the CMake script if the underlying test process returned a nonzero status.

## Dependencies
- No `include(...)` calls appear here; the module relies on variables and macros already present in the CMake run.
- Runtime command dependencies inferred from the file: `${squish_pre_command}`, `${squish_module_dir}/Squish4RunTestCase.bat`, `${squish_module_dir}/Squish4RunTestCase.sh`, `${squish_module_dir}/SquishRunTestCase.bat`, `${squish_module_dir}/SquishRunTestCase.sh`, `${squish_post_command}`.

## Integration Points
- The file sits in the test execution path behind `FindSquish`/`squish_add_test`, bridging CTest’s CMake-script execution to external Squish server and runner binaries.
- Notable state handoff variables: `CMAKE_MATCH_1`, `CMAKE_MATCH_2`, `WIN32`, `UNIX`.

## Risks
- The script shells out to external GUI-test tooling and trusts caller-supplied paths, wrappers, and environment variables. Failures can stem from timing, stale servers, missing AUT registration, or platform-specific launcher differences rather than from CMake logic itself.

## Test/Build Signals
- This script promotes its child process result into CMake script success or failure: nonzero `test_rv` triggers `message(FATAL_ERROR ...)`, so CTest/build logs become the authoritative signal.
