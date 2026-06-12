# Research: sources/cmake/Modules/Linker/GNUgold.cmake

## Purpose
Defines shared linker capability variables and warning-as-error behavior for a linker family used by multiple languages.

## Important APIs/Data Structures
Defined entry points: macro `__linker_gnugold`. Included modules: `Linker/GNU`. Notable invoked helpers: `__linker_gnu`. Key variables/properties: `CMAKE_${lang}_LINK_DEPENDS_USE_LINKER`.

## Control Flow
Top-level execution mostly assigns cache and platform variables that downstream modules consume during later compiler tests and generator emission.

## Dependencies
Direct module dependencies: `Linker/GNU`.

## Integration Points
Its outputs populate `CMAKE_<LANG>_*` linker capability variables that generator backends and link rule templates consume.

## Risks
Most risk comes from the file being a thin wrapper: if the shared included module changes, behavior shifts here without local code differences.

## Test/Build Signals
Most validation is indirect: later compiler/link steps, find logic, or generated link commands reveal whether the configured variables are correct.
