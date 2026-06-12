# Research: sources/cmake/Source/cmCMakePresetsArgs.h

## Purpose
This header defines lightweight argument-holder classes used by preset-related CLI and workflow code to track selected preset names, preset files, and listing/freshness options.

## Important APIs/data structures
- `cmCMakePresetsArgsBase`: stores `PresetName` and `PresetsFile`, exposes `HasPresetsArg()` and `Clear()`.
- `cmCMakePresetsArgs`: extends the base with `bool ListPresets`.
- `cmCMakePresetsConfigureArgs`: replaces the simple boolean with `ListPresetsOption`, which can target configure/build/test/package/workflow/all listings.
- `cmCMakePresetsWorkflowArgs`: extends `cmCMakePresetsArgs` with `bool Fresh`.

## Control flow
- There is no parsing logic here. The classes are mutable state carriers with small virtual overrides for `HasPresetsArg()` and `Clear()`.
- `HasPresetsArg()` folds both explicit preset selection and list-mode flags into a single "did the user request preset behavior?" signal.

## Dependencies
- Only standard `string` is required.

## Integration points
- These types are clearly intended to be filled by command-line option parsing elsewhere and then consumed by preset execution/listing code.
- The virtual base makes it possible to share "preset-aware CLI state" logic across configure, workflow, and other command families.

## Risks
- The API is simple, but polymorphic mutable state can accumulate stale values if callers forget to invoke `Clear()`.
- `HasPresetsArg()` semantics differ slightly across derived classes, so generic callers must rely on the virtual override rather than inspecting fields directly.

## Test/build signals
- This header is low-risk build glue; the main validation signal is correct behavior of callers that reuse and clear these state objects across CLI invocations.
