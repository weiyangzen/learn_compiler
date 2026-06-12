# Research: sources/cmake/Source/cmCMakePresetsGraphReadJSON.cxx

## Purpose
This file implements the shared JSON reader for presets files. It parses the root schema, validates version and CMake minimum requirements, handles include expansion and include cycles, builds `File` reachability state, and loads raw preset arrays into the graph.

## Important APIs/data structures
- Local root schema structures: `CMakeVersion` and `RootPresets`.
- Condition parsing helpers: `ConditionHelper`, `SubConditionHelper`, `InvertCondition(...)`, plus JSON helper objects for each condition type.
- Common preset helper implementations: `PresetStringHelper`, `PresetNameHelper`, `PresetVectorStringHelper`, optional/int/bool helpers, `VendorHelper`, `PresetConditionHelper`, `EnvironmentMapHelper`, `SchemaHelper`.
- `cmCMakePresetsGraph::ReadJSONFile(...)`: the main file loader.
- Constants `MIN_VERSION = 1` and `MAX_VERSION = 12` define the supported schema range.

## Control flow
- `ReadJSONFile(...)` first deduplicates files using `SameFile(...)` and detects include cycles via the `inProgressFiles` stack.
- It parses the JSON root into `cmJSONState`, extracts the `version`, enforces feature gates for build/test/package/workflow/include/schema/comment support, and parses the full root with `RootPresetsHelper`.
- It validates `cmakeMinimumRequired` against the running CMake version.
- For each preset array, it:
1. assigns `OriginFile`,
2. immediately expands version-safe macros with `ExpandImmediateMacros`,
3. applies file-version feature checks,
4. inserts the preset into the graph maps and order vectors.
- After raw preset insertion, it expands include paths, resolves relative includes against the current file, recursively loads included files, and for root user presets implicitly also loads the project presets file if present.

## Dependencies
- `cmJSONHelpers`, `cmJSONState`, `cmVersion`, `cmSystemTools`, and the internal graph helpers.
- `cmCMakePresetsErrors` supplies every schema and version diagnostic.

## Integration points
- This file is the common loader used before the category-specific `ReadJSON*Presets.cxx` helpers hand back typed preset vectors.
- It populates `Files`, `OriginFile`, and `ReachableFiles`, which later graph phases rely on for inheritance and workflow safety.
- The common helper implementations here are reused by the category-specific reader files.

## Risks
- Version gating is dense and spread across root-level and per-preset checks; missing one field can make the supported schema inconsistent.
- Immediate macro expansion intentionally happens before inheritance and before graph merge, so changing that order would affect `fileDir` and include semantics.
- Include processing combines macro expansion, relative path rebasing, cycle detection, and root/user file policy; regressions here can be hard to diagnose.

## Test/build signals
- The file is a major integration hub, so build failures here tend to indicate schema-contract drift across many reader files.
- Runtime tests should cover version-restricted fields, include cycles, `CMakeUserPresets.json` auto-inclusion of `CMakePresets.json`, and duplicate preset-name rejection.
