# Research: sources/cmake/Tests/CPackComponentsDEB/RunCPackVerifyResult.cmake

## Purpose
This CMake script is a post-package verification step. It runs or inspects generated artifacts and turns packaging expectations into explicit pass/fail checks for the test suite.

## Important APIs/Data Structures
Locally defined helpers: `run_cpack`, `run_lintian`, `lintian_check_specific_errors`, `run_dpkgdeb`, `dpkgdeb_return_specific_metaentry`, `get_package_description`. Primary CMake commands exercised: `cmake_policy`, `include`, `message`, `if`, `endif`, `function`, `set`, `cmake_parse_arguments`, `file`, `execute_process`. Important variables/data holders include `options`, `oneValueArgs`, `multiValueArgs`, `_backup_lang`, `_backup_lc_all`, `ENV`, `ERROR_ACC`, `lintian_output`. The core helper API is `run_cpack()`, with `run_dpkgdeb()`, `run_lintian()`, and metadata extractors providing structured post-build inspection.

## Control Flow
The script is driven by function=6, foreach=2, if=20, execute_process=3. The file alternates between local variable setup and subprocess execution, then validates the returned status/output before continuing.

## Dependencies
Direct dependencies include `CMakeParseArguments`, `LINTIAN_EXECUTABLE`, `DPKGDEB_EXECUTABLE`, `system packaging tools and CPack generator support`.

## Integration Points
The script integrates with external Debian inspection tools and converts their output back into CMake-level assertions.

## Risks
The file encodes pass/fail behavior through explicit `message(FATAL_ERROR|SEND_ERROR)` checks, so even small wording or control-flow changes can flip the test outcome. It depends on subprocess behavior, which makes it sensitive to host tools, environment variables, and platform-specific command output.

## Test/Build Signals
Pass/fail is communicated through explicit CMake diagnostics. Subprocess return codes and captured stdout/stderr are part of the observable test signal. Compile-probe result variables are treated as the build signal under test.
