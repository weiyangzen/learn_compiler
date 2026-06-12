# Research: sources/cmake/Tests/CMakeGUI/instrumentation/check-data-dir.cmake

## Purpose
Post-processes a GUI instrumentation build directory to ensure expected instrumentation snippets, content files, and callback collection behavior were produced.

## Important APIs/Data Structures
- CMake script commands: `file(GLOB_RECURSE)`, `list(LENGTH)`, `list(GET)`, `file(READ)`, `string(JSON ...)`, `execute_process()`, `file(STRINGS)`.
- Inputs are path conventions under `${instrumentation_build_dir}/.cmake/instrumentation/v1`.

## Control Flow
- Counts query, configure snippet, generate snippet, and content files and terminates with `message(FATAL_ERROR)` if counts are unexpected.
- Reads the earliest configure snippet and extracts `cmakeContent` via `string(JSON ...)`.
- Verifies that the first configure snippet has no associated content file because a reconfigure interrupted generation.
- Runs `ctest --collect-instrumentation` and then checks that exactly one callback execution wrote `callback-count.txt`.

## Dependencies
- Requires `instrumentation_build_dir` and `CMAKE_CTEST_COMMAND` to be defined by the parent test driver.
- Depends on CMake’s built-in JSON parsing and file APIs.

## Integration Points
- Serves as an assertion layer for CMake’s instrumentation output directory contract.
- Invokes `ctest --collect-instrumentation`, so it bridges configure/generate artifacts with the collection callback path.

## Risks
- Highly dependent on exact instrumentation directory naming and file counts.
- The script assumes sorted glob order is meaningful for identifying the earliest configure snippet.

## Test/Build Signals
- Uses `FATAL_ERROR` for every failed invariant, making it suitable as a strict dashboard/test harness check.
- Validates both artifact presence and callback side effects.
