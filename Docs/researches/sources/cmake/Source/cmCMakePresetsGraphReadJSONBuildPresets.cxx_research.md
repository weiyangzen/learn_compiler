# Research: sources/cmake/Source/cmCMakePresetsGraphReadJSONBuildPresets.cxx

## Purpose
This file defines the JSON schema binding for build presets.

## Important APIs/data structures
- `PackageResolveModeHelper(...)` parses textual `resolvePackageReferences` values into `PackageResolveMode`.
- `BuildPresetHelper` is the `cmJSONHelperBuilder::Object<BuildPreset>` schema map.
- `cmCMakePresetsGraphInternal::BuildPresetsHelper(...)` wraps the preset object helper into a vector parser for the root `buildPresets` array.

## Control flow
- The parser accepts common preset metadata (`name`, `inherits`, `hidden`, `vendor`, display/description, `environment`, `condition`) plus build-specific fields like `configurePreset`, `jobs`, `targets`, `nativeToolOptions`, and `resolvePackageReferences`.
- `PackageResolveModeHelper(...)` rejects non-string or unknown values immediately as invalid presets.

## Dependencies
- `cmBuildOptions.h` for `PackageResolveMode`.
- Shared preset helpers from `cmCMakePresetsGraphInternal.h`.
- `cmJSONHelpers` and `cmCMakePresetsErrors`.

## Integration points
- Parsed `BuildPreset` instances flow into the common loader in [cmCMakePresetsGraphReadJSON.cxx](/home/sansha-2/Github/learn_compiler/sources/cmake/Source/cmCMakePresetsGraphReadJSON.cxx), then later into inheritance and expansion logic in [cmCMakePresetsGraph.cxx](/home/sansha-2/Github/learn_compiler/sources/cmake/Source/cmCMakePresetsGraph.cxx).

## Risks
- The schema accepts `targets` as either one string or a string vector through the shared helper, which is convenient but can hide malformed caller expectations.
- `resolvePackageReferences` is string-enum based; any new enum mode requires synchronized updates here and in downstream consumers.

## Test/build signals
- This file is mostly schema glue, so the main signals are parse-time acceptance/rejection of build preset fields and successful compilation against the `BuildPreset` data model.
