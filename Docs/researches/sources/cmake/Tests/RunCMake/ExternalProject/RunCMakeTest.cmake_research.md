# Research: sources/cmake/Tests/RunCMake/ExternalProject/RunCMakeTest.cmake

## Purpose
Acts as the suite driver that sequences configure/build/test cases and sets `RunCMake_*` harness variables. RunCMake suite for ExternalProject argument validation, step orchestration, downloads, environment handling, and CMP0114 semantics. Representative cases: BadIndependentStep1, BadIndependentStep2, NoOptions, SourceEmpty, SourceMissing, SourceDirExisting.

## Important APIs/Data Structures
- Helper entry points: `run_steps_CMP0114`, `__ep_test_source_dir_change`, `__ep_test_with_build`, `__ep_test_with_build_with_server`, `__ep_test_jobserver`, `__ep_test_BUILD_ALWAYS`, `__ep_test_CONFIGURE_HANDLED_BY_BUILD`, `check_steps_missing`.
- Key CMake commands: `cmake_minimum_required`, `include`, `unset`, `if`, `set`, `else`, `endif`, `run_cmake`, `macro`, `foreach`.
- Important state variables: `fs_delay`, `steps`, `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_NO_CLEAN`, `RunCMake_TEST_TIMEOUT`, `RunCMake_TEST_OUTPUT_MERGE`, `URL_FILE`, `DOWNLOAD_SERVER_TIMEOUT`.
- Embedded file/fixture references: `RepositoryInfo.txt`, `/DownloadServer.py`, `-python.txt`, `/once-configure.cmake`, `/once-build.cmake`, `/once-install.cmake`, `/always-configure.cmake`, `/always-build.cmake`.

## Control Flow
Control flow is organized around helper functions/macros that wrap repeated harness setup before invoking case-specific actions. Iteration is used to fan the same assertion pattern across multiple variants. Conditional branches gate generator-, policy-, or platform-specific behavior. The file hands off work to the `RunCMake` helper layer, which captures configure/build/test streams for golden-file comparison.

## Dependencies
- Includes/modules: `RunCMake`.
- Touches sibling fixtures or expected-output files: `RepositoryInfo.txt`, `/DownloadServer.py`, `-python.txt`, `/once-configure.cmake`, `/once-build.cmake`, `/once-install.cmake`, `/always-configure.cmake`, `/always-build.cmake`.
- Depends on suite-level command patterns such as `set`, `if`, `endif`, `file`, `include`, `ExternalProject_Add`.

## Integration Points
- Mentioned by sibling files in the same suite, especially `sources/cmake/Tests/RunCMake/ExternalProject/EnvVars.cmake`.
- Lives under the `ExternalProject` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Driver files are high leverage: a small variable or cleanup mistake can invalidate many cases or hide suite-wide regressions.
- Assertions are often exact-string or exact-file-shape checks, which can be brittle across generators and platform path formatting.
- Timing and environment sensitivity can make failures intermittent or host-dependent.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Explicit build/test execution is present through `run_cmake_command(...)`, so the file participates in post-configure verification rather than configure-only coverage.
- Local fixture references (RepositoryInfo.txt, /DownloadServer.py, -python.txt, /once-configure.cmake) show which generated or source artifacts the test expects to exist.
