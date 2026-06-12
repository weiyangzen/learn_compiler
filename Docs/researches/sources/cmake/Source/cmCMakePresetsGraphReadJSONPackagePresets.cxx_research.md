# Research: sources/cmake/Source/cmCMakePresetsGraphReadJSONPackagePresets.cxx

## Purpose
This file defines the JSON schema binding for package presets.

## Important APIs/data structures
- `OutputHelper` parses the nested `output` object into `DebugOutput` and `VerboseOutput`.
- `VariablesHelper` parses string-to-string `variables`.
- `PackagePresetHelper` binds the full package preset schema, including `configurePreset`, generator/configuration vectors, package metadata fields, and `condition`.
- `cmCMakePresetsGraphInternal::PackagePresetsHelper(...)` exposes the array parser used by the root reader.

## Control flow
- The parser handles shared preset fields first, then package-specific fields such as `generators`, `configurations`, `configFile`, `output`, `packageName`, `packageVersion`, `packageDirectory`, and `vendorName`.
- `variables` is stricter than configure cache variables: values must be strings, not booleans or objects.

## Dependencies
- `cmJSONHelpers`, `cmJSONState`, `cmCMakePresetsErrors`, and shared preset helpers.

## Integration points
- Parsed package presets later inherit from parents, optionally inherit configure environments, and undergo workflow/reachability validation in [cmCMakePresetsGraph.cxx](/home/sansha-2/Github/learn_compiler/sources/cmake/Source/cmCMakePresetsGraph.cxx).

## Risks
- The looser-looking field names around package metadata are all plain strings; missing downstream validation would allow semantically incomplete presets to enter the graph unless inheritance catches them.
- The separate `variables` string map differs from configure `cacheVariables`, so callers cannot assume cross-preset field parity.

## Test/build signals
- Parse tests should focus on the `output` object, string-only `variables`, and condition support.
- Build-time coupling is modest; most failures would show up as schema binding mismatches against `PackagePreset`.
