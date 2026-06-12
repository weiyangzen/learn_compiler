# Research: sources/cmake/.gitlab/ci/download_qt.cmake

## Purpose
Qt dependency fetcher for package-oriented CI jobs; selects platform-specific archives, verifies hashes, and extracts them into `.gitlab`.

## Important APIs/Data Structures
- Key cache/config variables: qt_tar_workdir, qt_files, qt_url_root, qt_url_path, qt_subdir, qt_host_subdir, qt_url_prefix
- Primary CMake commands: include, file(DOWNLOA, message

## Control Flow
- Main branching/iteration points: if ("$ENV{CMAKE_CONFIGURATION}" MATCHES "windows.*package") | if ("$ENV{CMAKE_CONFIGURATION}" MATCHES "windows_x86_64_package") | elseif ("$ENV{CMAKE_CONFIGURATION}" MATCHES "windows_i386_package") | elseif ("$ENV{CMAKE_CONFIGURATION}" MATCHES "windows_arm64_package") | else () | elseif ("$ENV{CMAKE_CONFIGURATION}" MATCHES "windows") | elseif ("$ENV{CMAKE_CONFIGURATION}" MATCHES "macos") | if ("$ENV{CMAKE_CONFIGURATION}" MATCHES "macos10.10_package")
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- Direct in-scope dependencies: sources/cmake/.gitlab/ci/download_qt_hashes.cmake
- External/runtime dependencies mentioned in the file: Git, CMake, Qt, tar

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/os-macos.yml

## Risks
- Some paths depend on internal or privileged infrastructure, so external contributors may be unable to reproduce this job locally.
- Failure handling is intentionally strict; small environment drift can fail the whole job early instead of degrading gracefully.

## Test/Build Signals
- Includes an integrity-verification step, which is a strong setup signal before later stages run.

