# Research: sources/cmake/Tests/TryCompile/old_and_new_signature_tests.cmake

## Purpose
This file is a CMake configuration fragment for top-level `TryCompile` coverage. It contributes one part of the test matrix by declaring a project, helper macro, or validation step.

## Important APIs/Data Structures
- Core CMake commands: `try_compile`, `EXPECT_PASS`, `if`, `message`, `else`, `file`, `endif`, `EXPECT_FAIL`, `set`, `string`.
- Key variables/properties: `_c_flags`, `CMAKE_C_FLAGS`, `SHOULD_PASS`, `OUTPUT_VARIABLE`, `TRY_OUT`, `EXPECT_PASS`, `COPY_FILE`, `NOT`.
- Referenced sibling fixtures: `check_a_b.c`, `exit_success.c`, `exit_with_error.c`, `expect_arg.c`, `fail.c`, `fail2a.c`, `fail2b.c`, `pass.c`.

## Control Flow
Execution is top-down: it starts with `try_compile()`, then `EXPECT_PASS()`, then continues through `try_compile()`, `EXPECT_PASS()`, `if()`, `message()`. The main branching points are 22 `if()` blocks, 2 `function()` blocks.

## Dependencies
- Included CMake modules/fragments: `${CMAKE_ROOT}/Modules/TestForANSIForScope.cmake`.
- Local file dependencies visible from the same subset: `check_a_b.c`, `exit_success.c`, `exit_with_error.c`, `expect_arg.c`, `fail.c`, `fail2a.c`, `fail2b.c`, `pass.c`.

## Integration Points
- The file integrates through the sibling `CMakeLists.txt` or `.cmake` harness that builds or validates it as part of the test suite.
- Closest same-subset handoff points: `CMakeLists.txt`, `check_a_b.c`, `exit_success.c`, `exit_with_error.c`, `expect_arg.c`, `fail.c`.
- At the suite level, it contributes to top-level `TryCompile` coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- The file directly drives configure/build probes, so success is visible through result variables and golden stderr/stdout/config fixtures.
