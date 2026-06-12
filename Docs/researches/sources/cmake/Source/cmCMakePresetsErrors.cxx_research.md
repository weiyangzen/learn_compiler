# Research: sources/cmake/Source/cmCMakePresetsErrors.cxx

## Purpose
This file implements concrete presets error messages and small context extractors used during JSON parsing, inheritance validation, include processing, diagnostic-version gating, and workflow checking.

## Important APIs/data structures
- `getPreset(...)`, `getPresetName(...)`, `getVariableName(...)` inspect `cmJSONState::parseStack` to recover the current preset or cache variable context.
- A large set of `void` helpers call `cmJSONState::AddError(...)` or `AddErrorAtValue(...)` with message text tuned to preset semantics.
- Factory-style helpers such as `UNRECOGNIZED_VERSION_RANGE(...)`, `UNRECOGNIZED_CMAKE_VERSION(...)`, `INVALID_CONDITION_OBJECT(...)`, and `INVALID_ROOT_OBJECT(...)` integrate with `cmJSONHelperBuilder` object validation.

## Control flow
- The implementation is mostly direct message emission, but the top helper trio is important:
- `getPreset(...)` only recognizes parse stacks rooted under `configurePresets`, `packagePresets`, `buildPresets`, or `testPresets`.
- `getPresetName(...)` looks for a `"name"` member in the recovered preset object.
- `getVariableName(...)` derives a compound `"variable X for preset Y"` fragment from the parse stack for more precise cache-variable errors.

## Dependencies
- `cmJSONState` is the central sink for all errors.
- `cmStringAlgorithms` supplies `cmStrCat`.
- `JsonErrors::INVALID_NAMED_OBJECT(...)` is reused to build object-key validation closures.

## Integration points
- JSON helper builders in the various `ReadJSON*.cxx` files rely on these functions to produce uniform schema diagnostics.
- Graph validation code in [cmCMakePresetsGraph.cxx](/home/sansha-2/Github/learn_compiler/sources/cmake/Source/cmCMakePresetsGraph.cxx) calls semantic helpers such as cyclic inheritance, invalid macro expansion, and workflow reachability errors.

## Risks
- `getPreset(...)` intentionally ignores workflow presets, so callers expecting workflow name recovery from the parse stack cannot use it as-is.
- Error strings encode version numbers and field names directly; if the schema evolves, stale messages here can mislead users even if logic elsewhere is updated.
- Because several helpers ignore the passed `Json::Value const*`, location precision depends on callers selecting the right error variant.

## Test/build signals
- The file is easy to compile but semantically sensitive: parse tests commonly assert exact error strings and context.
- The presence of many version-gated helpers is a strong signal that schema compatibility tests should cover multiple preset file versions.
