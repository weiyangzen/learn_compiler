# Research: sources/cmake/Source/CPack/cmCPackExternalGenerator.h

## Purpose
This header declares the CPack generator that exports package metadata to external tooling rather than directly producing a native installer/archive format.

## Important APIs/Data Structures
- `cmCPackExternalGenerator` derives from `cmCPackGenerator` and fixes the default output extension to `.json`.
- It overrides `InitializeInternal`, `PackageFiles`, `SupportsComponentInstallation`, and all major install/staging hooks.
- `StagingEnabled()` is the key private policy method that decides whether inherited staging behavior runs at all.
- Nested classes `cmCPackExternalVersionGenerator` and `cmCPackExternalVersion1Generator` define a versioned JSON schema writer interface.
- `Generator` holds the active version-writer implementation as a `std::unique_ptr`.

## Control Flow
- The header shows a generator that can intercept nearly every stage of the base packaging pipeline, not just the final archive creation step.
- Versioned nested classes indicate a two-stage flow: initialization chooses a schema version, then `PackageFiles()` emits JSON through that version adapter.
- Because component installation support is hard-coded to `true`, external consumers can receive component metadata even if they later choose to ignore staging.

## Dependencies
- Inherits the full option/staging/component contract from `cmCPackGenerator`.
- Forward-declares `Json::Value`, keeping JSON dependency weight mostly in the implementation.
- Includes `cm_sys_stat.h` because the install hook signatures use `mode_t`.

## Integration Points
- Designed for factory construction through `cmCPackTypeMacro`.
- Acts as a bridge between CPack's internal option/component model and arbitrary downstream packagers driven by JSON plus optional CMake scripts.
- The overridden install hooks make this class an integration seam for tooling that wants CPack metadata without necessarily using CPack's staged filesystem.

## Risks
- The nested version-writer abstraction means generator correctness depends on initialization selecting a valid schema implementation.
- Because most install hooks can become no-ops, callers must understand whether external packaging relies on staged content or only on metadata.
- Any future schema version adds another nested class and selection path, so drift between module-script negotiation and compiled writers is a likely maintenance risk.

## Test/Build Signals
- Compile-time interface signals are strong because this class overrides nearly every inherited staging hook.
- Runtime behavior is easy to validate through the emitted JSON file and the presence or absence of staged outputs depending on `CPACK_EXTERNAL_ENABLE_STAGING`.
