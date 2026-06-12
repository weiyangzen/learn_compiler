# Research: sources/cmake/Source/cmCMakePresetsGraph.h

## Purpose
This header defines the in-memory model for CMake presets and the graph object that reads, stores, validates, expands, lists, and resolves configure/build/test/package/workflow presets.

## Important APIs/data structures
- `cmCMakePresetsGraph`: owns parse state, errors, preset maps, ordering vectors, source directory, and loaded files.
- Nested schema types:
- `Preset`: common base with `Name`, `Inherits`, `Hidden`, `OriginFile`, display metadata, condition evaluation, environment, and virtual inheritance hooks.
- `ConfigurePreset`, `BuildPreset`, `TestPreset`, `PackagePreset`, `WorkflowPreset`: specialized derived types that mirror the JSON schema.
- Supporting structures include `File`, `CacheVariable`, `Condition`, `PresetPair<T>`, `PresetResolveResult<T>`, and enums such as `ArchToolsetStrategy`, `TraceEnableMode`, `PresetResolveStatus`, and `ReadOption`.
- Public operations: `ReadProjectPresets`, `GetGeneratorForPreset`, listing functions, `ResolvePreset`, and `FormatPresetError`.

## Control flow
- The header expresses a two-phase model:
- Unexpanded data is stored in `PresetPair<T>::Unexpanded`.
- Successfully macro-expanded and condition-enabled data lands in `PresetPair<T>::Expanded`.
- Resolution APIs return structured status rather than throwing or only returning null.
- Inheritance customization is delegated to each preset type through `VisitPresetBeforeInherit`, `VisitPresetInherit`, and `VisitPresetAfterInherit`.

## Dependencies
- `cmJSONState`, `cmDiagnostics`, `cmStateTypes`, and `CTest/cmCTestTypes.h` show that the graph spans JSON parsing, diagnostics schema, target/package resolve enums, and CTest-specific preset features.
- Standard containers and `cm::optional` dominate the data model.

## Integration points
- The reader implementation files populate these types from JSON.
- CLI or command code can use the graph both to list presets and to resolve a named preset into an expanded, validated object.
- `File::ReachableFiles` encodes include-file reachability, which other stages use for inheritance and workflow safety checks.

## Risks
- The schema is broad and nested, especially for `TestPreset`, so any field addition or version gate must stay synchronized across parsing, inheritance, macro expansion, and validation.
- `OriginFile` is a raw pointer into `Files`; lifetime is managed by the graph, so consumers must not outlive it.
- The virtual inheritance hooks define many correctness invariants; incomplete updates in derived preset logic can silently skew merged state.

## Test/build signals
- Successful compilation is a strong signal because many implementation files instantiate these nested types and explicit templates.
- `ResolvePreset` and listing APIs suggest a natural surface for end-to-end tests: parse files, resolve names, inspect disabled/hidden/error cases, and compare printed lists.
