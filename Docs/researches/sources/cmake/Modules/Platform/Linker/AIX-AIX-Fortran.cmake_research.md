# Research: sources/cmake/Modules/Platform/Linker/AIX-AIX-Fortran.cmake

## Purpose
Platform/linker dispatch shim that selects the appropriate Apple, Android, or AIX linker configuration include for one language.

## Important APIs/Data Structures
Included modules: `Platform/Linker/AIX-AIX`. Notable invoked helpers: `__aix_linker_aix`.

## Control Flow
Top-level flow is dispatch-oriented: it includes a shared module and immediately invokes one macro, so all substantive behavior is inherited from that shared implementation.

## Dependencies
Direct module dependencies: `Platform/Linker/AIX-AIX`.

## Integration Points
It participates in CMake’s platform loading pipeline, typically through `CMakeDetermineSystem`, `CMakeSystemSpecificInitialize`, compiler modules, or language-specific platform includes.

## Risks
The module encodes niche platform conventions that are difficult to exercise in mainstream CI, so regressions may persist until users on that platform report them.

## Test/Build Signals
This file is mostly declarative, so the main build signal is whether downstream modules can include it without policy, variable, or command errors.
