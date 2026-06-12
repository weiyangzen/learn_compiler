# Research: sources/cmake/Modules/CTestUseLaunchers.cmake

## Purpose
Enables CTest launch wrappers for compile, link, and custom commands so dashboard builds can attribute warnings and errors to the originating target and source path.

## Important APIs/Data Structures
Important data structures are the command templates `CTEST_LAUNCH_COMPILE`, `CTEST_LAUNCH_LINK`, and `CTEST_LAUNCH_CUSTOM`, plus the global properties `RULE_LAUNCH_COMPILE`, `RULE_LAUNCH_LINK`, and `RULE_LAUNCH_CUSTOM`. Inputs come from `CTEST_USE_LAUNCHERS`, `CTEST_USE_LAUNCHERS_DEFAULT`, the generator name, and `CMAKE_CL_SHOWINCLUDES_PREFIX`.

## Control Flow
The module lazily initializes `CTEST_USE_LAUNCHERS` from the environment when not already set, disables launcher use for unsupported generators, then builds shared option strings. Ninja and FASTBuild receive an extra include-filter prefix. Finally it installs the launcher command lines into global rule-launch properties.

## Dependencies
Direct dependencies are `CMAKE_CTEST_COMMAND`, generator-specific placeholders such as `<TARGET_NAME>` and `<SOURCE>`, and the buildsystem generators that understand `RULE_LAUNCH_*` properties.

## Integration Points
Projects usually reach this file via `include(CTest)`, but it can also be included directly. Its outputs are consumed later during generated compile and link rules, with CTest interpreting `--launch` metadata at build time.

## Risks
Launcher mode only works on a subset of generators, and both CMake and CTest must agree on the launcher setting. If the placeholders or command templates drift from generator expectations, diagnostics can become misattributed or builds can fail outright.

## Test/Build Signals
The concrete signal is that generated build rules invoke `ctest --launch ... --` instead of calling compilers directly. Dashboard warning/error attribution is the main runtime verification path.
