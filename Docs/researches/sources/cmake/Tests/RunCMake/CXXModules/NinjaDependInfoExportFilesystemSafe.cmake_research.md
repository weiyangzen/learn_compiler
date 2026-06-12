# Research: sources/cmake/Tests/RunCMake/CXXModules/NinjaDependInfoExportFilesystemSafe.cmake

## Purpose
File facts: extension `.cmake`, 86 lines, 2420 characters, located under `sources/cmake/Tests/RunCMake/CXXModules`.
- Provides case-specific CMake logic for the `NinjaDependInfoExportFilesystemSafe` scenario in this RunCMake subset.

## Important APIs/Data Structures
- Core CMake commands observed: set, enable_language, if, message, endif, add_library, target_sources, target_compile_features, set_property, install.
- Notable properties/keys manipulated: EXPORT_NAME.
- Important variables flowing through the file: CMAKE_CURRENT_SOURCE_DIR, CMAKE_BINARY_DIR.

## Control Flow
- Branching is driven by generator, platform, or feature variables, so the same file can validate different code paths depending on the test environment.

## Dependencies
- Content references other listed files, including sources/cmake/Tests/RunCMake/CXXModules/sources/module-impl.cxx, sources/cmake/Tests/RunCMake/CXXModules/sources/module-internal-part-impl.cxx, sources/cmake/Tests/RunCMake/CXXModules/sources/module-internal-part.cxx, sources/cmake/Tests/RunCMake/CXXModules/sources/module-part-impl.cxx.
- Depends on the surrounding RunCMake/RunCTest harness to predefine cache and environment variables before evaluation.

## Integration Points
- Consumes harness variables exported by the RunCMake/CTest driver layer, so its semantics depend on how the surrounding test orchestration seeds those values.
- Touches install/export surfaces, so downstream checks compare generated metadata rather than only configure-time success.

## Risks
- Most assertions are encoded indirectly through properties, so regressions can appear as subtle metadata mismatches rather than obvious syntax failures.

## Test/Build Signals
- Status and error messages emitted here are part of the externally compared stdout/stderr fixtures in this subset.
