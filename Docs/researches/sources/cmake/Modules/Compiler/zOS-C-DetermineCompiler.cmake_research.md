# Research: sources/cmake/Modules/Compiler/zOS-C-DetermineCompiler.cmake

## Purpose
This file identifies the z/OS C compiler variant that uses IBM C predefined macros and delegates version parsing to a shared internal helper.

## Important APIs/Data Structures
It sets `_compiler_id_pp_test` to require `__IBMC__` and `__COMPILER_VER__`, then includes `IBMCPP-C-DetermineVersionInternal.cmake`. The included file is responsible for defining the version-computation snippet consumed by the compiler-ID framework.

## Control Flow
Execution is minimal: define the preprocessor predicate, then include the shared version parser. There is no branching or runtime command generation in this fragment itself.

## Dependencies
Its direct dependency is the sibling helper `IBMCPP-C-DetermineVersionInternal.cmake`, referenced through `CMAKE_CURRENT_LIST_DIR`. It also depends on CMake's compiler-ID infrastructure interpreting the variables it contributes.

## Integration Points
The module participates in compiler identification for z/OS C builds. Successful detection selects the right downstream compiler configuration module elsewhere in CMake.

## Risks
The file assumes the helper include exists and that `__COMPILER_VER__` remains the authoritative version macro. Because the actual version logic is outsourced, this fragment is sensitive to changes in the helper without containing any validation of its own.

## Test/Build Signals
The main signal is successful configuration-time compiler detection on z/OS C toolchains. Failures would appear as unresolved compiler IDs or missing version information during language enablement.
