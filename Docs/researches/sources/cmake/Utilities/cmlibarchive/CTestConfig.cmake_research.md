# Research: sources/cmake/Utilities/cmlibarchive/CTestConfig.cmake

## Purpose
This file provides CDash/CTest submission metadata for the vendored libarchive subtree. It does not build code; it tells CTest what project name to report and where nightly submissions should be sent.

## Important APIs/data structures
- `CTEST_PROJECT_NAME` is set to `libarchive`.
- `CTEST_NIGHTLY_START_TIME` defines the nightly boundary as `01:00:00 UTC`.
- `CTEST_DROP_METHOD`, `CTEST_DROP_SITE`, `CTEST_DROP_LOCATION`, and `CTEST_DROP_SITE_CDASH` define the HTTP submission endpoint at `my.cdash.org`.

## Control flow
There is no procedural logic beyond variable assignment. When CTest reads this file, it uses the declared values to label and submit dashboards.

## Dependencies
- Consumed by CTest/CDash tooling rather than by the compiler or runtime library.
- Related to the top-level `include(CTest)` in the vendored `CMakeLists.txt`.

## Integration points
- If the libarchive subtree is tested through CTest, these settings determine the remote dashboard project and submission URL.
- The file serves as metadata alongside the larger configuration pipeline in `sources/cmake/Utilities/cmlibarchive/CMakeLists.txt`.

## Risks
- The comment notes the file should be moved into `build/cmake`, which signals a small maintenance mismatch with upstream structure.
- Hardcoded CDash endpoints can become stale if upstream infrastructure changes.
- Because it targets upstream libarchive dashboards, the values may be informational only in CMake's vendored context.

## Test/build signals
- This file is itself a test-infrastructure signal: it shows the subtree is wired for CTest/CDash reporting.
- There are no compile signals or feature probes here, only dashboard submission configuration.
