# Research: sources/cmake/Tests/CMakeOnly/CheckLanguage/CMakeLists.txt

## Purpose
This `CMakeLists.txt` acts as the control file for a focused regression scenario. It sets up variables, commands, and assertions needed for that one test surface.

## Important APIs/Data Structures
Primary CMake commands exercised: `cmake_minimum_required`, `project`, `include`, `set`, `if`, `endif`, `unset`, `list`, `foreach`, `check_language`. Important variables/data holders include `langs`, `expect_C`, `expect_CXX`, `expect_OBJC`, `expect_OBJCXX`, `expect_NoSuchLanguage`, `LANGUAGES`. The key data structure is the `CMAKE_<LANG>_COMPILER` result variable family populated by `check_language()`.

## Control Flow
The script is driven by foreach=1, if=6. The flow is configure-time only: set state, optionally branch on platform or configuration variables, and emit an error when expectations are violated.

## Dependencies
Direct dependencies include `CheckLanguage`.

## Integration Points
Its main integration point is the surrounding regression harness that locates this file by path and interprets its success/failure behavior.

## Risks
The file encodes pass/fail behavior through explicit `message(FATAL_ERROR|SEND_ERROR)` checks, so even small wording or control-flow changes can flip the test outcome. The behavior is environment-sensitive because discovery results vary with installed SDKs, compilers, and packaging tools.

## Test/Build Signals
Pass/fail is communicated through explicit CMake diagnostics. Compile-probe result variables are treated as the build signal under test.
