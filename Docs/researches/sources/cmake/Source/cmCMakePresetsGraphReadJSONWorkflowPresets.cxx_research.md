# Research: sources/cmake/Source/cmCMakePresetsGraphReadJSONWorkflowPresets.cxx

## Purpose
This file defines the JSON schema binding for workflow presets and workflow steps.

## Important APIs/data structures
- `WorkflowStepTypeHelper(...)` parses step `type` into `WorkflowPreset::WorkflowStep::Type`.
- `WorkflowStepHelper` binds one step object with `type` and `name`.
- `WorkflowStepsHelper` parses the `steps` array.
- `WorkflowPresetHelper` binds workflow preset metadata plus `steps`.
- `cmCMakePresetsGraphInternal::WorkflowPresetsHelper(...)` exposes the root-array parser.

## Control flow
- The parser is intentionally narrow: workflow presets have no inheritance or configure-environment fields at parse time, only metadata and ordered steps.
- Invalid or missing step types are rejected immediately through `WorkflowStepTypeHelper(...)`.

## Dependencies
- `cmJSONHelpers`, `cmCMakePresetsErrors`, and shared preset helper functions.

## Integration points
- After parsing, workflow presets are validated in [cmCMakePresetsGraph.cxx](/home/sansha-2/Github/learn_compiler/sources/cmake/Source/cmCMakePresetsGraph.cxx) for step ordering, reachability, and single configure-root consistency.

## Risks
- The parse layer is intentionally minimal, so most semantic correctness is deferred; malformed step graphs are only caught later.
- Step `name` uses the generic string helper rather than the stricter preset-name helper, so semantic validation depends on later lookup.

## Test/build signals
- Parse tests should cover invalid step types and malformed step arrays.
- End-to-end validation needs graph-level tests because this file does not enforce workflow sequencing rules by itself.
