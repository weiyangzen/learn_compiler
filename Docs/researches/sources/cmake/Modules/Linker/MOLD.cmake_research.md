# Research: sources/cmake/Modules/Linker/MOLD.cmake

## Purpose
Defines shared linker capability variables and warning-as-error behavior for a linker family used by multiple languages.

## Important APIs/Data Structures
Defined entry points: macro `__linker_mold`. Included modules: `Linker/AppleClang`, `Linker/GNU`. Notable invoked helpers: `__linker_appleclang`, `__linker_gnu`.

## Control Flow
Execution is branch-heavy and gates behavior on platform, compiler family, generator, or cache variables.

## Dependencies
Direct module dependencies: `Linker/AppleClang`, `Linker/GNU`.

## Integration Points
Its outputs populate `CMAKE_<LANG>_*` linker capability variables that generator backends and link rule templates consume.

## Risks
Most risk comes from the file being a thin wrapper: if the shared included module changes, behavior shifts here without local code differences.

## Test/Build Signals
This file is mostly declarative, so the main build signal is whether downstream modules can include it without policy, variable, or command errors.
