# Research: sources/cmake/Source/cmTargetPropertyComputer.h

## Purpose
Declares a templated helper that computes special target properties not stored directly in `cmPropertyMap`, notably imported locations and the synthesized `SOURCES` list.

## Important APIs/Data Structures
`GetProperty` first tries `GetLocation`, then `GetSources`. `GetLocation` recognizes `LOCATION`, `LOCATION_<CONFIG>`, and `<CONFIG>_LOCATION` for executable/library-like targets and delegates imported-path resolution to the target type via `ImportedLocation`. `GetSources` is declared here and specialized by `cmTarget.cxx`.

## Control Flow
The template logic first resolves computed location properties, aborting if that path emitted a fatal error. If the property is `SOURCES`, it asks the specialization to flatten source entries into a returned `cmValue`. Other property names return null so normal property lookup can continue elsewhere.

## Dependencies
Depends on `cmStateTypes`, `cmStringAlgorithms`, `cmSystemTools`, `cmValue`, and `cmMakefile`.

## Integration Points
`cmTarget::GetComputedProperty` calls this helper. `cmTarget.cxx` provides the `ImportedLocation<cmTarget>` and `GetSources<cmTarget>` specializations used for real target objects.

## Risks
The file codifies compatibility-sensitive behavior around `LOCATION` properties. If the template admits unsupported target types or misroutes errors, callers may get stale paths instead of configure-time failures.

## Test/Build Signals
Tests should cover imported versus non-imported location lookups and correct `SOURCES` synthesis when generator expressions are present. Template compilation against `cmTarget` is the core build signal.
