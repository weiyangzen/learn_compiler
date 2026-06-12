# Research: sources/cmake/Tests/CPackComponentsDEB/RunCPackVerifyResult-shlibdeps-with-ORIGIN-RPATH-failure.cmake

## Purpose
This CMake script is a post-package verification step. It runs or inspects generated artifacts and turns packaging expectations into explicit pass/fail checks for the test suite.

## Important APIs/Data Structures
Primary CMake commands exercised: `if`, `message`, `endif`, `include`, `set`, `run_cpack`, `string`. Important variables/data holders include `actual_output`. The core helper API is `run_cpack()`, with `run_dpkgdeb()`, `run_lintian()`, and metadata extractors providing structured post-build inspection.

## Control Flow
The script is driven by if=2. The flow is configure-time only: set state, optionally branch on platform or configuration variables, and emit an error when expectations are violated.

## Dependencies
Direct dependencies include `${CPackComponentsDEB_SOURCE_DIR}/RunCPackVerifyResult.cmake`, `system packaging tools and CPack generator support`.

## Integration Points
Its main integration point is the surrounding regression harness that locates this file by path and interprets its success/failure behavior.

## Risks
The file encodes pass/fail behavior through explicit `message(FATAL_ERROR|SEND_ERROR)` checks, so even small wording or control-flow changes can flip the test outcome. Pattern-based assertions can fail if error text or path normalization changes across platforms.

## Test/Build Signals
Pass/fail is communicated through explicit CMake diagnostics.
