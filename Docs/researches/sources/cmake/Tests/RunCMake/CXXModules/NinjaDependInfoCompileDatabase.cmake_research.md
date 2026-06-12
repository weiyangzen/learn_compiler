# Research: sources/cmake/Tests/RunCMake/CXXModules/NinjaDependInfoCompileDatabase.cmake

## Purpose
File facts: extension `.cmake`, 56 lines, 1639 characters, located under `sources/cmake/Tests/RunCMake/CXXModules`.
- Provides case-specific CMake logic for the `NinjaDependInfoCompileDatabase` scenario in this RunCMake subset.

## Important APIs/Data Structures
- Core CMake commands observed: set, enable_language, if, message, endif, add_library, target_sources, target_compile_features, set_property.
- Notable properties/keys manipulated: EXPORT_BUILD_DATABASE.
- Important variables flowing through the file: CMAKE_CURRENT_SOURCE_DIR.

## Control Flow
- Branching is driven by generator, platform, or feature variables, so the same file can validate different code paths depending on the test environment.

## Dependencies
- Content references other listed files, including sources/cmake/Tests/RunCMake/CXXModules/sources/module-impl.cxx, sources/cmake/Tests/RunCMake/CXXModules/sources/module-internal-part-impl.cxx, sources/cmake/Tests/RunCMake/CXXModules/sources/module-internal-part.cxx, sources/cmake/Tests/RunCMake/CXXModules/sources/module-part-impl.cxx.
- Depends on the surrounding RunCMake/RunCTest harness to predefine cache and environment variables before evaluation.

## Integration Points
- Consumes harness variables exported by the RunCMake/CTest driver layer, so its semantics depend on how the surrounding test orchestration seeds those values.

## Risks
- Most assertions are encoded indirectly through properties, so regressions can appear as subtle metadata mismatches rather than obvious syntax failures.

## Test/Build Signals
- Status and error messages emitted here are part of the externally compared stdout/stderr fixtures in this subset.
