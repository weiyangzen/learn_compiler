# Research: sources/cmake/Tests/RunCMake/function/CMAKE_CURRENT_FUNCTION.cmake

## Purpose
- This is a narrow CMake regression script used by the `RunCMake` test suite to trigger one behavior and make the resulting control flow observable.
- The file is intentionally self-contained so that failures point to a single language or command feature rather than a larger project graph.

## Important APIs/Data Structures
- Primary CMake commands or callable entry points visible here: `set()`, `if()`, `message()`, `endif()`.
- Notable variables or symbolic tokens present in the file: `CMAKE_CURRENT_LIST_FILE`, `CMAKE_CURRENT_LIST_DIR`, `CMAKE_CURRENT_FUNCTION`, `SEND_ERROR`, `CMAKE_CURRENT_FUNCTION_LIST_FILE`, `CMAKE_CURRENT_FUNCTION_LIST_DIR`, `CMAKE_CURRENT_FUNCTION_LIST_LINE`.

## Control Flow
- Control flow is driven by `if()` branches; local `function()` definitions; diagnostic `message()` assertions.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/function` subtree and therefore depends on the shared RunCMake testing conventions for that suite.
- Nearby companion artifacts in the same scenario include `sources/cmake/Tests/RunCMake/function/CMAKE_CURRENT_FUNCTION-stdout.txt`.

## Integration Points
- The main integration point is the `RunCMake/function` harness, which executes or references this file as part of an isolated regression scenario.

## Risks
- The main risk is semantic drift between the test's narrow expectation and the broader CMake behavior it is intended to pin down.

## Test/Build Signals
- This artifact contributes to `RunCMake/function` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- Visible self-checks include SEND_ERROR: `CMAKE_CURRENT_FUNCTION` is not expected to be set here; SEND_ERROR: `CMAKE_CURRENT_FUNCTION_LIST_FILE` is not expected to be set here; SEND_ERROR: `CMAKE_CURRENT_FUNCTION_LIST_DIR` is not expected to be set here, showing that the script encodes its own pass/fail conditions.
- Command usage such as `set()`, `if()`, `message()`, `endif()` indicates whether the file contributes at configure time, script time, or post-build verification time.
