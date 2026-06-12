# Research: sources/cmake/Tests/MSVCRuntimeChecks/override-Fortran.cmake

## Purpose
Overrides or seeds CMake variables for the surrounding `MSVCRuntimeChecks` test, primarily through settings like `delimiter`, `lang`.

## Important APIs/Data Structures
- Variables set or overridden: `delimiter`, `lang`
- Key CMake properties/variables referenced: `CMAKE_CURRENT_LIST_DIR`

## Control Flow
- Execution is declarative and proceeds in file order through commands such as `set`, `include`.

## Dependencies
- Direct script/module dependencies: `include(${CMAKE_CURRENT_LIST_DIR}/override-common.cmake)`

## Integration Points
- Integrates with sibling directories or helper modules, so behavior can span multiple configure scopes and generated files.

## Risks
- Highly toolchain- and platform-sensitive; false failures can come from unsupported generators, missing language enablement, or vendor-specific flag differences.

## Test/Build Signals
- Primary signal is whether CMake can configure the directory without policy, syntax, or dependency errors.
