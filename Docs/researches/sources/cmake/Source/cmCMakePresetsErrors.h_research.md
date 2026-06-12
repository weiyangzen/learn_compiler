# Research: sources/cmake/Source/cmCMakePresetsErrors.h

## Purpose
This header centralizes the error-reporting API for presets parsing and resolution. It gives the JSON readers and graph resolver a single namespace of semantic error constructors instead of scattering hard-coded messages.

## Important APIs/data structures
- Context helpers: `getPreset`, `getPresetName`, `getVariableName`.
- File/root/version validators: `FILE_NOT_FOUND`, `INVALID_ROOT`, `NO_VERSION`, `INVALID_VERSION`, `UNRECOGNIZED_VERSION`.
- Preset-specific validators: `INVALID_PRESET`, `INVALID_PRESET_NAMED`, `DUPLICATE_PRESETS`, `CYCLIC_PRESET_INHERITANCE`, `INVALID_MACRO_EXPANSION`, `INVALID_CONFIGURE_PRESET`, `PRESET_MISSING_FIELD`.
- Version-gated feature errors: `BUILD_TEST_PRESETS_UNSUPPORTED`, `PACKAGE_PRESETS_UNSUPPORTED`, `WORKFLOW_PRESETS_UNSUPPORTED`, `INCLUDE_UNSUPPORTED`, `INSTALL_PREFIX_UNSUPPORTED`, `TRACE_UNSUPPORTED`, and others.
- Structured JSON error factories: `UNRECOGNIZED_VERSION_RANGE`, `UNRECOGNIZED_CMAKE_VERSION`, `INVALID_*_OBJECT`, `INVALID_ROOT_OBJECT`.
- Diagnostic-version helpers: `DIAGNOSTIC_UNSUPPORTED`, `DIAGNOSTIC_REMOVED`.

## Control flow
- The header declares only pure utility functions. Callers invoke them when schema, version, reachability, or workflow invariants fail.
- Several functions return `JsonErrors::ErrorGenerator`, allowing JSON helper builders to lazily produce path-aware validation errors.

## Dependencies
- `cmJSONHelpers.h` and `cmJSONState` define the JSON validation framework.
- `Json::Value` is used so diagnostics can point at exact nodes.
- `cm/string_view` supports compact diagnostic helper signatures.

## Integration points
- Every presets JSON reader file depends on this namespace for user-facing errors.
- The graph builder and resolver use the same API so schema and semantic errors share message style and state handling.

## Risks
- Message text here is effectively part of the diagnostics contract; changing wording can break tests that match exact errors.
- Because helpers derive context from `cmJSONState::parseStack`, callers depend on consistent parse-stack maintenance elsewhere.

## Test/build signals
- The header is a schema contract for the presets subsystem. Build breaks would surface immediately if helper signatures drift from JSON builder usage.
- Runtime validation is typically through parse-error tests that assert exact failure cases and line/context reporting.
