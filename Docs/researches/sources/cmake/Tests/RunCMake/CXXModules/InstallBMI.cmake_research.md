# Research: sources/cmake/Tests/RunCMake/CXXModules/InstallBMI.cmake

## Purpose
File facts: extension `.cmake`, 25 lines, 525 characters, located under `sources/cmake/Tests/RunCMake/CXXModules`.
- Provides case-specific CMake logic for the `InstallBMI` scenario in this RunCMake subset.

## Important APIs/Data Structures
- Core CMake commands observed: set, enable_language, add_library, target_sources, install.

## Control Flow
- Control flow is straightforward and declarative: top-level commands run in file order during configure or check execution.

## Dependencies
- Content references other listed files, including sources/cmake/Tests/RunCMake/CXXModules/sources/cxx-anchor.cxx.

## Integration Points
- Touches install/export surfaces, so downstream checks compare generated metadata rather than only configure-time success.

## Risks
- The main risk is silent expectation drift if sibling fixtures evolve without corresponding updates to this scenario script.

## Test/Build Signals
- The file contributes build/test signal indirectly through configure-time success and any generated artifacts consumed by sibling checks.
