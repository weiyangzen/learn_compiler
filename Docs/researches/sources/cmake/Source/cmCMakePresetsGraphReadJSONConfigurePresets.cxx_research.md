# Research: sources/cmake/Source/cmCMakePresetsGraphReadJSONConfigurePresets.cxx

## Purpose
This file defines the JSON schema binding and diagnostic-version validation for configure presets, the richest preset kind in the subsystem.

## Important APIs/data structures
- Enum parsers: `ArchToolsetStrategyHelper`, `TraceEnableModeHelper`, `TraceOutputFormatHelper`.
- Object/value helpers: `ArchToolsetHelper(...)`, `VariableValueHelper`, `VariableHelper`, `VariablesHelper`.
- Diagnostic mapping helpers: `GetJSONName<...>()`, `PresetWarningsHelper`, `PresetErrorsHelper`, `PresetDebugHelper`, `PresetTraceHelper`.
- `ConfigurePresetHelper`: full JSON schema binder for `ConfigurePreset`.
- `CheckDiagnostics(...)` overloads validate version compatibility for warning/error categories and the deprecated `dev` alias.

## Control flow
- The schema accepts either strings or structured `{ value, strategy }` objects for `architecture` and `toolset`.
- Cache variables can be `bool`, `string`, `object`, or `null`, and are normalized into `cm::optional<CacheVariable>`.
- Warning and error objects are parsed into `std::map<cmDiagnosticCategory, bool>` using JSON field-name conversion derived from diagnostic enum names.
- `CheckDiagnostics(...)` enforces per-category minimum supported preset versions and handles the `dev` compatibility split:
- before version 12, `dev` is mapped into `CMD_AUTHOR`;
- at version 12 and later, `dev` is rejected as removed.

## Dependencies
- `cmDiagnostics`, `cmStateTypes`, and `cmTraceEnums`-backed types define many configure-only fields.
- Shared helpers and error generators come from `cmCMakePresetsGraphInternal` and `cmCMakePresetsErrors`.

## Integration points
- Parsed configure presets are inserted by the common reader, then later used as the environment/generator anchor for build, test, and package presets.
- The diagnostic maps influence configure-time warning/error behavior elsewhere in CMake, so this schema file is a key bridge from JSON into diagnostic policy.

## Risks
- The field surface is large and version-sensitive, especially diagnostics and trace settings.
- The `dev` compatibility logic is easy to regress because it is both parsing and semantic validation, not just schema binding.
- Cache variable coercion from JSON booleans to CMake `TRUE`/`FALSE` strings is intentional and user-visible.

## Test/build signals
- Good regression signals include parsing string-vs-object `architecture/toolset`, cache variable coercion, trace gating, and version-specific diagnostic acceptance/rejection.
- Compile-time coupling is high because this file references many enums and helper templates.
