# Research: sources/cmake/Tests/RunCMake/Emscripten/RunCMakeTest.cmake

## Purpose
Acts as the suite driver that sequences configure/build/test cases and sets `RunCMake_*` harness variables. RunCMake suite for Emscripten platform behavior, try_run/enable_language handling, and linker feature mapping. Representative cases: ${case}, ${case}-build, ${test}-${subtest}-build, C-enable, C-WHOLE_ARCHIVE, C-CheckTypeSize.

## Important APIs/Data Structures
- Helper entry points: `run_toolchain`, `run_cmake_target`.
- Key CMake commands: `include`, `if`, `file`, `message`, `endif`, `function`, `set`, `run_cmake_with_options`, `run_cmake_command`, `endfunction`.
- Important state variables: `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_NO_CLEAN`, `RunCMake_TEST_OUTPUT_MERGE`, `EMCC_SUFFIX`, `c_comp`, `cxx_comp`, `comp_ar`.

## Control Flow
Control flow is organized around helper functions/macros that wrap repeated harness setup before invoking case-specific actions. Iteration is used to fan the same assertion pattern across multiple variants. Conditional branches gate generator-, policy-, or platform-specific behavior. The file hands off work to the `RunCMake` helper layer, which captures configure/build/test streams for golden-file comparison.

## Dependencies
- Includes/modules: `RunCMake`.
- Depends on suite-level command patterns such as `set`, `target_link_libraries`, `enable_language`, `add_library`, `message`, `add_executable`.

## Integration Points
- Lives under the `Emscripten` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Driver files are high leverage: a small variable or cleanup mistake can invalidate many cases or hide suite-wide regressions.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Explicit build/test execution is present through `run_cmake_command(...)`, so the file participates in post-configure verification rather than configure-only coverage.
