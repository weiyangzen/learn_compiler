# Research: sources/cmake/Tests/RunCMake/Autogen_common/utils.cmake

## Purpose
This CMake script encodes a focused RunCMake scenario centered on `function, execute_process, if` and related commands, usually to prove one policy edge case or dependency rule.

## Important APIs/Data Structures
Defined helpers: `run_make_program()`, `count_substring()`, `not_expect()`, `expect_only_once()`, `expect_n_times()`, `autogen_executable_test()` Primary commands: `function()`, `execute_process()`, `if()`, `set()`, `endif()`, `message()`, `endfunction()`, `string()`

## Control Flow
Execution enters through helper definitions such as `run_make_program()`, `count_substring()`, `not_expect()`, `expect_only_once()` and then follows the file-level statements that call them. Branching is driven by CMake conditionals like `if`, `while`, `else`, `block`, `foreach`, which gate generator-, platform-, or policy-specific behavior. The active steps are mostly side effects from `execute_process()`, `run_cmake_with_options()`, `run_cmake_command()`, `run_make_program()`, so control flow is declarative and build-system oriented rather than algorithmic.

## Dependencies
Dependencies visible in the file include the external `RunCMake` test harness module, the `cmake` executable invoked through `CMAKE_COMMAND`.

## Integration Points
This file integrates primarily through CMake evaluation order inside its directory, either as the main case script or as a helper included by a sibling case.

## Risks
Key risks are that generator-specific branches can diverge as backends evolve.

## Test/Build Signals
Test/build signals come from `run_cmake_with_options()`, `run_cmake_command()`, which either configure the case or trigger the build step whose outputs are checked by sibling fixtures.
