# Research: sources/cmake/Modules/CTestCoverageCollectGCOV.cmake

## Purpose
Defines `ctest_coverage_collect_gcov()`, a dashboard-script helper that gathers `.gcda` coverage artifacts, runs `gcov`, packages the resulting `.gcov` files plus metadata, and emits a tarball ready for `ctest_submit(CDASH_UPLOAD)`.

## Important APIs/Data Structures
Public API: `function(ctest_coverage_collect_gcov)`. Key data and variables: parsed options `QUIET`, `GLOB`, `DELETE`; arguments `TARBALL`, `SOURCE`, `BUILD`, `GCOV_COMMAND`, `GCOV_OPTIONS`, `TARBALL_COMPRESSION`; working lists such as `gcda_files`, `label_files`, and `target_dirs`; generated metadata files including `data.json` and `Labels.json`.

## Control Flow
The function parses arguments, resolves default source/build/gcov paths from `CTEST_*` variables, validates the compression mode, then discovers `.gcda` files either by recursively globbing or by reading `CMakeFiles/TargetDirectories.txt`. It runs `gcov` per coverage directory, applies exclusion handling and optional deletion, collects label and uncovered-file metadata, and finally archives everything into the requested tarball.

## Dependencies
Direct dependencies visible in this file are standard CMake commands plus the surrounding CTest script environment, especially `CTEST_SOURCE_DIRECTORY`, `CTEST_BINARY_DIRECTORY`, `CTEST_COVERAGE_COMMAND`, `CTEST_EXTRA_COVERAGE_GLOB`, and `CTEST_CUSTOM_COVERAGE_EXCLUDE`. It also assumes `gcov` and tar-capable `cmake -E` packaging support are available.

## Integration Points
The module is meant for `ctest -S` dashboard scripts rather than project configure logic. Its output tarball integrates with CDash upload flows, and it also depends on generator output such as `TargetDirectories.txt` and per-target `Labels.json` files produced elsewhere in the build.

## Risks
The implementation is sensitive to path layout, stale `.gcda` files, incorrect `gcov` selection, and mismatches between generated target directories and the current build tree. The optional `DELETE` mode is destructive for coverage inputs after packaging, so a failed archive step can lose data if the surrounding workflow is not careful.

## Test/Build Signals
Build and test signals come from successful `gcov` execution, presence of discovered `.gcda` files, creation of the tarball, and downstream acceptance by `ctest_submit(CDASH_UPLOAD)`. Failures surface through explicit `message(FATAL_ERROR)` checks and non-empty diagnostic output when `QUIET` is not enabled.
