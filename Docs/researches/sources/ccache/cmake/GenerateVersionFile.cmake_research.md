# Research: sources/ccache/cmake/GenerateVersionFile.cmake

## Purpose
This module materializes generated version source files used by the runtime and Windows resource metadata.

## Important APIs/Data Structures
- Input variable: `CCACHE_VERSION`.
- Generated outputs: `src/ccache/version.cpp`, and on Windows `version.rc` plus `ccache.exe.manifest`.
- Windows-only parsed fields: `CCACHE_RCVERSION_MAJOR`, `..._MINOR`, `..._PATCH`, and `CCACHE_RCVERSION`.

## Control Flow
It first configures `version.cpp` unconditionally. On Windows it parses a dotted semantic version into comma-separated resource fields when possible, falls back to `0,0,0,0` otherwise, and configures the `.rc` and manifest templates.

## Dependencies
It depends on `CCACHE_VERSION` having been computed earlier and on the presence of the template files under `cmake/`.

## Integration Points
- `src/ccache/CMakeLists.txt` includes `version.cpp` in the framework source list.
- Windows packaging and executable metadata rely on the generated resource and manifest files.

## Risks
Non-semver development versions intentionally collapse to a zeroed Windows resource version, which may reduce fidelity for prerelease builds. Otherwise the module is low-risk and deterministic.

## Test/Build Signals
Presence of generated files and successful compilation of `version.cpp` are the immediate signals; on Windows, correct executable metadata is the downstream validation.
