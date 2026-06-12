# Research: sources/cmake/Tests/RunCMake/AndroidMK/expectedInstallAndroidMK.txt

## Purpose

`expectedInstallAndroidMK.txt` is a static fixture consumed by the `RunCMake/AndroidMK` tests. Its value lies in the exact content and path identity rather than executable behavior.

## Important APIs and Data Structures

The file is pure fixture data rather than executable logic. Its important payload is the recorded content `LOCAL_PATH.*call my-dir.*`; `_IMPORT_PREFIX.*LOCAL_PATH./../..`; `include.*CLEAR_VARS.*`.

## Control Flow

The file has no intrinsic control flow. Its contents are consumed by the neighboring test or generated-code path as static input, so ordering only matters to the parser or byte-for-byte comparison performed elsewhere.

## Dependencies

The file is consumed indirectly by the harness in `sources/cmake/Tests/RunCMake/AndroidMK/RunCMakeTest.cmake`. Its strongest dependency is exact textual stability because the tests compare literal content rather than normalized semantics.

## Integration Points

The file integrates into the `RunCMake/AndroidMK` test lane under `sources/cmake/Tests/RunCMake/AndroidMK`. It is wired into configuration by `sources/cmake/Tests/RunCMake/AndroidMK/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/AndroidMK/RunCMakeTest.cmake`. It relies on companion fixtures in the same directory, notably `AndroidMK-check.cmake`, `AndroidMK-stdout.txt`, `AndroidMK.cmake`, `CMakeLists.txt`, `RunCMakeTest.cmake`, `bar.c`.

## Risks

The risk is fixture drift: if the consuming code changes its schema or lookup rules, this static data can become stale while still looking superficially correct.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/AndroidMK/RunCMakeTest.cmake`. Success comes from the surrounding test continuing to consume the file without schema or path mismatches.
