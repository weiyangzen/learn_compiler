# Research: sources/cmake/Modules/Platform/HP-UX-GNU-CXX.cmake

## Purpose
Thin platform adapter that includes a shared platform module or invokes a family macro for a specific language/compiler pairing.

## Important APIs/Data Structures
Included modules: `Platform/HP-UX-GNU`. Notable invoked helpers: `__hpux_compiler_gnu`.

## Control Flow
Top-level flow is dispatch-oriented: it includes a shared module and immediately invokes one macro, so all substantive behavior is inherited from that shared implementation.

## Dependencies
Direct module dependencies: `Platform/HP-UX-GNU`.

## Integration Points
It participates in CMake’s platform loading pipeline, typically through `CMakeDetermineSystem`, `CMakeSystemSpecificInitialize`, compiler modules, or language-specific platform includes.

## Risks
The module encodes niche platform conventions that are difficult to exercise in mainstream CI, so regressions may persist until users on that platform report them.

## Test/Build Signals
Most validation is indirect: later compiler/link steps, find logic, or generated link commands reveal whether the configured variables are correct.
