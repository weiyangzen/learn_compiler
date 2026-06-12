# Research: sources/cmake/Modules/Platform/AIX-GNU.cmake

## Purpose
Shared AIX compiler-family configuration that defines runtime path flags, shared-library recipes, and export-list generation behavior.

## Important APIs/Data Structures
Defined entry points: macro `__aix_compiler_gnu`. Key variables/properties: `__AIX_COMPILER_GNU`, `CMAKE_SHARED_LIBRARY_RUNTIME_${lang}_FLAG`, `CMAKE_SHARED_LIBRARY_RUNTIME_${lang}_FLAG_SEP`, `CMAKE_SHARED_LIBRARY_LINK_${lang}_FLAGS`, `CMAKE_${lang}_USE_IMPLICIT_LINK_DIRECTORIES_IN_RUNTIME_PATH`, `CMAKE_${lang}_VERBOSE_LINK_FLAG`, `CMAKE_EXECUTABLE_CREATE_${lang}_FLAGS`, `CMAKE_${lang}_LINK_FLAGS`, `CMAKE_${lang}_CREATE_SHARED_LIBRARY`, `CMAKE_${lang}_CREATE_SHARED_LIBRARY_ARCHIVE`.

## Control Flow
Execution is branch-heavy and gates behavior on platform, compiler family, generator, or cache variables. Several early-return paths short-circuit when the module is irrelevant for the active host/platform/toolchain combination.

## Dependencies
Dependencies are minimal and mostly limited to CMake built-ins plus whatever shared module is included upstream/downstream.

## Integration Points
It participates in CMake’s platform loading pipeline, typically through `CMakeDetermineSystem`, `CMakeSystemSpecificInitialize`, compiler modules, or language-specific platform includes.

## Risks
The module encodes niche platform conventions that are difficult to exercise in mainstream CI, so regressions may persist until users on that platform report them.

## Test/Build Signals
Most validation is indirect: later compiler/link steps, find logic, or generated link commands reveal whether the configured variables are correct.
