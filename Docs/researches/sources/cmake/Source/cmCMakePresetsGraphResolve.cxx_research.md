# Research: sources/cmake/Source/cmCMakePresetsGraphResolve.cxx

## Purpose
This file implements preset lookup and user-facing error formatting for already-loaded preset graphs.

## Important APIs/data structures
- `ResolvePreset<T>(...)` returns `PresetResolveResult<T>` with `StatusCode`, `ErrorPresetName`, and `Preset`.
- `FormatPresetError<T>(...)` converts `PresetResolveStatus` into an explanatory string for configure/build/test/package presets.
- Explicit template instantiations cover `ConfigurePreset`, `BuildPreset`, `TestPreset`, and `PackagePreset`.

## Control flow
- `ResolvePreset(...)` performs a simple ordered decision tree:
1. missing name -> `NotFound`
2. hidden preset -> `Hidden`
3. no expanded preset -> `InvalidMacroExpansion`
4. expanded preset with false condition -> `Disabled`
5. otherwise return a pointer to the expanded preset
- `FormatPresetError(...)` maps each non-success status to a descriptive string including preset kind and target directory.

## Dependencies
- `cmCMakePresetsGraph.h` for types and enums.
- `cmStringAlgorithms` for `cmStrCat`.

## Integration points
- This file is the final read-side API for consumers that need a named preset after the graph has already been loaded and expanded.
- The distinction between `Unexpanded.Hidden`, `Expanded` existence, and `Expanded->ConditionResult` mirrors the lifecycle built in the graph core.

## Risks
- Consumers must remember that "invalid macro expansion" is represented by missing `Expanded`, not a separate error object.
- The resolver intentionally does not handle workflow presets, so callers resolving workflows need a different path or a future extension.

## Test/build signals
- This file is a good target for focused unit tests because each status path is explicit and deterministic.
- Explicit template instantiations are a link-time signal: adding a new preset kind requires synchronized resolver support if callers need typed resolution.
