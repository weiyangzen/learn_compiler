# Research: sources/cmake/.gitlab/ci/download_qt_hashes.cmake

## Purpose
Hash manifest consumed by `download_qt.cmake` to verify downloaded Qt archives before extraction.

## Important APIs/Data Structures
- Key cache/config variables: qt-5.9.9-macosx10.10-x86_64-arm64.tar.xz_hash, 6.9.3-0-202509261207qtbase-MacOS-MacOS_15-Clang-MacOS-MacOS_15-X86_64-ARM64.7z_hash, 6.9.3-0-202509261208qtbase-Windows-Windows_11_23H2-MSVC2022-Windows-Windows_11_23H2-X86_64.7z_hash, qt-6.10.1-win-arm64-msvc_v145-1.zip_hash, qt-6.10.1-win-i386-msvc_v145-1.zip_hash, qt-6.10.1-win-x86_64-msvc_v145-1.zip_hash

## Control Flow
- Flow is mostly declarative: values are set during parse time and later consumed by the configure, build, test, or install stages.

## Dependencies
- External/runtime dependencies mentioned in the file: Qt, tar

## Integration Points
- Referenced by these in-scope files: sources/cmake/.gitlab/ci/download_qt.cmake

## Risks
- Primary risk is configuration drift: these files are mostly glue, so stale version pins or mismatched assumptions can break many jobs at once.

## Test/Build Signals
- Signal is mainly indirect: later configure/build/test jobs fail if this file provides bad inputs.

