# Research: sources/cmake/Tests/RunCMake/CXXModules/VisualStudioNoSyntheticTargets.cmake

## Purpose
File facts: extension `.cmake`, 27 lines, 894 characters, located under `sources/cmake/Tests/RunCMake/CXXModules`.
- Provides case-specific CMake logic for the `VisualStudioNoSyntheticTargets` scenario in this RunCMake subset.

## Important APIs/Data Structures
- Core CMake commands observed: enable_language, if, message, endif, add_library, target_sources, set_target_properties, add_executable, target_link_libraries.
- Important variables flowing through the file: CMAKE_CURRENT_SOURCE_DIR.

## Control Flow
- Branching is driven by generator, platform, or feature variables, so the same file can validate different code paths depending on the test environment.

## Dependencies
- Content references other listed files, including sources/cmake/Tests/RunCMake/CXXModules/sources/module-simple-use.cxx, sources/cmake/Tests/RunCMake/CXXModules/sources/module-simple.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/deep-chain/e.cxx.
- Depends on the surrounding RunCMake/RunCTest harness to predefine cache and environment variables before evaluation.

## Integration Points
- Consumes harness variables exported by the RunCMake/CTest driver layer, so its semantics depend on how the surrounding test orchestration seeds those values.

## Risks
- The main risk is silent expectation drift if sibling fixtures evolve without corresponding updates to this scenario script.

## Test/Build Signals
- Status and error messages emitted here are part of the externally compared stdout/stderr fixtures in this subset.
