# Research: sources/cmake/Modules/Linker/AIX.cmake

## Purpose
Defines shared linker capability variables and warning-as-error behavior for a linker family used by multiple languages.

## Important APIs/Data Structures
Defined entry points: macro `__linker_aix`. Key variables/properties: `CMAKE_${lang}_LINK_OPTIONS_WARNING_AS_ERROR`.

## Control Flow
Top-level execution mostly assigns cache and platform variables that downstream modules consume during later compiler tests and generator emission.

## Dependencies
Dependencies are minimal and mostly limited to CMake built-ins plus whatever shared module is included upstream/downstream.

## Integration Points
Its outputs populate `CMAKE_<LANG>_*` linker capability variables that generator backends and link rule templates consume.

## Risks
The module encodes niche platform conventions that are difficult to exercise in mainstream CI, so regressions may persist until users on that platform report them.

## Test/Build Signals
Most validation is indirect: later compiler/link steps, find logic, or generated link commands reveal whether the configured variables are correct.
