# Research: sources/cmake/Modules/CMakeSystemSpecificInformation.cmake

## Purpose
- Loads target-platform information after compiler selection and records enough prefix-path state to let later logic reason about install and staging prefixes.

## Important APIs/Data Structures
- `_cmake_record_install_prefix()` snapshots `CMAKE_INSTALL_PREFIX`, `CMAKE_STAGING_PREFIX`, and counts of how often each appears in `CMAKE_SYSTEM_PREFIX_PATH`.
- The main module variables are `CMAKE_SYSTEM_INFO_FILE`, `_INCLUDED_SYSTEM_INFO_FILE`, and the loaded sentinel `CMAKE_SYSTEM_SPECIFIC_INFORMATION_LOADED`.

## Control Flow
- The module includes `CMakeGenericSystem`, then attempts to include `Platform/${CMAKE_SYSTEM_NAME}`.
- If that platform file is missing, it emits guidance for users to share their cache and platform file details with the upstream project and copies `CMakeCache.txt` to `CopyOfCMakeCache.txt` when possible.
- It optionally includes an extra-generator-specific discovery module, copies shared-library prefix/suffix values to module-library variables when the platform did not define separate module semantics, and sets its loaded sentinel.

## Dependencies
- Depends on `CMAKE_SYSTEM_NAME`, `CMAKE_EXTRA_GENERATOR`, `CMAKE_SYSTEM_PREFIX_PATH`, `CMAKE_BINARY_DIR`, and bundled platform modules.

## Integration Points
- Called during language enablement by `cmGlobalGenerator::EnableLanguage`, making it part of the platform-initialization pipeline.
- Extra-generator includes such as Eclipse discovery hooks are extension points layered on top of base platform setup.

## Risks
- Unknown systems do not hard-fail immediately; instead the module proceeds after warnings, which can defer problems until later generator or compile stages.
- Prefix-path counting is snapshot-based and only useful if later code actually calls `_cmake_record_install_prefix`.

## Test/Build Signals
- Successful platform resolution is visible through `CMAKE_SYSTEM_INFO_FILE`, platform variables populated by the included file, and the loaded sentinel.
- Missing platform support generates explicit messages and a copied cache file for diagnostic submission.
