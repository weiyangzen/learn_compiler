# Research: sources/cmake/Modules/Linker/AIX-Fortran.cmake

## Purpose
Thin linker-profile adapter that includes a shared linker module and invokes its macro for one language.

## Important APIs/Data Structures
Included modules: `Linker/AIX`. Notable invoked helpers: `__linker_aix`.

## Control Flow
Top-level flow is dispatch-oriented: it includes a shared module and immediately invokes one macro, so all substantive behavior is inherited from that shared implementation.

## Dependencies
Direct module dependencies: `Linker/AIX`.

## Integration Points
Its outputs populate `CMAKE_<LANG>_*` linker capability variables that generator backends and link rule templates consume.

## Risks
The module encodes niche platform conventions that are difficult to exercise in mainstream CI, so regressions may persist until users on that platform report them.

## Test/Build Signals
This file is mostly declarative, so the main build signal is whether downstream modules can include it without policy, variable, or command errors.
