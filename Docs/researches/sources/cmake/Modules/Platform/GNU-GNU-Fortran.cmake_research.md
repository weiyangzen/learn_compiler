# Research: sources/cmake/Modules/Platform/GNU-GNU-Fortran.cmake

## Purpose
Thin platform adapter that includes a shared platform module or invokes a family macro for a specific language/compiler pairing.

## Important APIs/Data Structures
Included modules: `Platform/GNU-GNU`. Notable invoked helpers: `__gnu_compiler_gnu`. Key variables/properties: `CMAKE_SHARED_LIBRARY_LINK_Fortran_FLAGS`.

## Control Flow
Top-level flow is dispatch-oriented: it includes a shared module and immediately invokes one macro, so all substantive behavior is inherited from that shared implementation.

## Dependencies
Direct module dependencies: `Platform/GNU-GNU`.

## Integration Points
It participates in CMake’s platform loading pipeline, typically through `CMakeDetermineSystem`, `CMakeSystemSpecificInitialize`, compiler modules, or language-specific platform includes.

## Risks
Most risk comes from the file being a thin wrapper: if the shared included module changes, behavior shifts here without local code differences.

## Test/Build Signals
Most validation is indirect: later compiler/link steps, find logic, or generated link commands reveal whether the configured variables are correct.
