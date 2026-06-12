# Research: sources/cmake/Source/cmCMakePresetsGraphReadJSONTestPresets.cxx

## Purpose
This file defines the JSON schema binding for test presets, including the most deeply nested option objects in the presets subsystem.

## Important APIs/data structures
- Enum/value parsers:
- `TestPresetOutputVerbosityHelper`
- `TestPresetOutputTruncationHelper`
- `TestPresetExecutionShowOnlyHelper`
- `TestPresetExecutionModeHelper`
- `TestPresetExecutionNoTestsActionHelper`
- `TestPresetExecutionJobsHelper`
- Nested optional schema helpers for `OutputOptions`, `FilterOptions`, `IncludeOptions::IndexOptions`, `ExcludeOptions::FixturesOptions`, `ExecutionOptions`, and `RepeatOptions`.
- `TestPresetHelper`: full object binder for `TestPreset`.
- `cmCMakePresetsGraphInternal::TestPresetsHelper(...)`: array parser.

## Control flow
- Output parsing accepts nested booleans, strings, ints, and the truncation enum.
- Filter parsing supports either a structured include index object or a string index file path.
- Execution parsing treats `jobs` specially:
- unsigned integer means an explicit job count;
- empty string means processor-count-based jobs and is represented as `cm::optional<cm::optional<unsigned int>>` with an inner `nullopt`.
- The top-level test preset helper composes all nested optional helpers and common preset fields.

## Dependencies
- `CTest/cmCTestTypes.h` provides the truncation enum.
- Shared preset helpers and error APIs provide the primitive validators and diagnostics.

## Integration points
- The common reader later applies version gates for `testOutputTruncation`, `outputJUnitFile`, processor-count jobs, and `testPassthroughArguments`, so this schema file intentionally parses some fields that may still be rejected later.
- Expanded test presets are consumed by workflow-step validation and configure-environment inheritance in the graph core.

## Risks
- The nested optional structure is complex and easy to misunderstand, especially the double-optional `Jobs` representation.
- Several fields are only conditionally legal by schema version, so parser acceptance alone does not imply the preset is valid.
- String-vs-object flexibility for include index is convenient but increases edge cases.

## Test/build signals
- Strong regression signals include `jobs: ""`, repeat mode parsing, include index string/object duality, and rejection of invalid enums.
- Compile-time coupling is high because the file touches many nested `TestPreset` types.
