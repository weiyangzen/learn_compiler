# Research: sources/cmake/Tests/CPackComponentsDEB/RunCPackVerifyResult-components-lintian-dpkgdeb-checks.cmake

## Purpose
This CMake script is a post-package verification step. It runs or inspects generated artifacts and turns packaging expectations into explicit pass/fail checks for the test suite.

## Important APIs/Data Structures
Primary CMake commands exercised: `if`, `message`, `endif`, `include`, `set`, `run_cpack`, `list`, `find_program`, `foreach`, `lintian_check_specific_errors`. Important variables/data holders include `expected_file_mask`, `expected_count`, `actual_output`, `lintian_output_errors_all`, `STRINGS_TO_AVOID`, `dpkgdeb_output_errors_all`. The core helper API is `run_cpack()`, with `run_dpkgdeb()`, `run_lintian()`, and metadata extractors providing structured post-build inspection.

## Control Flow
The script is driven by foreach=2, if=8. The flow is configure-time only: set state, optionally branch on platform or configuration variables, and emit an error when expectations are violated.

## Dependencies
Direct dependencies include `${CPackComponentsDEB_SOURCE_DIR}/RunCPackVerifyResult.cmake`, `LINTIAN_EXECUTABLE`, `DPKGDEB_EXECUTABLE`, `system packaging tools and CPack generator support`.

## Integration Points
The script integrates with external Debian inspection tools and converts their output back into CMake-level assertions.

## Risks
The file encodes pass/fail behavior through explicit `message(FATAL_ERROR|SEND_ERROR)` checks, so even small wording or control-flow changes can flip the test outcome. The behavior is environment-sensitive because discovery results vary with installed SDKs, compilers, and packaging tools.

## Test/Build Signals
Pass/fail is communicated through explicit CMake diagnostics. Compile-probe result variables are treated as the build signal under test.
