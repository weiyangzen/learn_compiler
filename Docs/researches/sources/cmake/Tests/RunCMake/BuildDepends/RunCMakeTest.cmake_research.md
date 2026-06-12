# Research: sources/cmake/Tests/RunCMake/BuildDepends/RunCMakeTest.cmake

## Purpose
This driver orchestrates the `BuildDepends` RunCMake cases by invoking configure or build checks across sibling fixtures and expected outputs.

## Important APIs/Data Structures
Defined helpers: `run_BuildDepends()`, `run_RepeatCMake()`, `run_ReGeneration()` Primary commands: `include()`, `if()`, `execute_process()`, `set()`, `message()`, `else()`, `endif()`, `function()` Named artifacts: `.step1.cmake`, `RunCMake-check-file check.cmake`, `.step2.cmake`, `.step3.cmake`, `f CMakeLists.txt BuildUnderSource.cmake BuildUnderSource.c`, ` test re-generation of project even if CMakeLists.txt`

## Control Flow
Execution enters through helper definitions such as `run_BuildDepends()`, `run_RepeatCMake()`, `run_ReGeneration()` and then follows the file-level statements that call them. Branching is driven by CMake conditionals like `if`, `else`, `foreach`, which gate generator-, platform-, or policy-specific behavior. The active steps are mostly side effects from `execute_process()`, `file()`, `run_cmake()`, `run_cmake_command()`, `run_BuildDepends()`, `configure_file()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include `include(RunCMake)`, `include(${RunCMake_SOURCE_DIR}/${CASE}.step1.cmake OPTIONAL)`, `include(${RunCMake_SOURCE_DIR}/${CASE}.step2.cmake OPTIONAL)`, `include(${RunCMake_SOURCE_DIR}/${CASE}.step3.cmake OPTIONAL)`, `include("${RunCMake_BINARY_DIR}/LinkDependsCheck-build/LinkDependsUseLinker.cmake")`, `add_subdirectory(mysubdir)`, `.step1.cmake`, `RunCMake-check-file check.cmake`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that timestamp or filesystem-resolution sensitivity can make the test flaky on slow or coarse-grained filesystems; generator-specific branches can diverge as backends evolve; dependency-scanner behavior is toolchain-dependent, so small compiler or linker changes can invalidate expectations.

## Test/Build Signals
Test/build signals come from `run_cmake()`, `run_cmake_command()`, `project()`, `run_cmake_with_options()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
