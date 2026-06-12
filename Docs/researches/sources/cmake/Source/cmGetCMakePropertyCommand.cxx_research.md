# Research: sources/cmake/Source/cmGetCMakePropertyCommand.cxx

## Purpose

This file implements the `get_cmake_property()` command. It retrieves a small set of global CMake-level properties or compatibility shims and stores the result in a makefile variable.

## Important APIs And Data Structures

- `cmGetCMakePropertyCommand(args, status)`: the single command entry point.
- Special recognized selectors are `VARIABLES`, `MACROS`, and `COMPONENTS`.
- The command writes results through `cmMakefile::AddDefinition`.

## Control Flow

The command first validates that at least two arguments were supplied. It initializes the output to `"NOTFOUND"`, then dispatches on the requested property name:

- `VARIABLES` returns the current makefile's `VARIABLES` property.
- `MACROS` returns the `MACROS` property only when CMP0217 is not `NEW`.
- `COMPONENTS` serializes install components from the global generator.
- Any other non-empty name is treated as a global property lookup on `cmState`.

The selected string is then stored in the output variable in the current makefile scope.

## Dependencies

Direct dependencies are `cmExecutionStatus`, `cmGlobalGenerator`, `cmMakefile`, `cmPolicies`, `cmState`, `cmList`, and `cmValue`.

## Integration Points

- Reads global install-component state from `cmGlobalGenerator`.
- Reads CMake global properties from `cmState`.
- Respects CMP0217 for historical `MACROS` behavior.

## Risks

- The behavior is intentionally special-cased rather than generic, so callers may assume unsupported property names behave like command-specific aliases when they do not.
- The `MACROS` branch is policy-sensitive and can disappear under `NEW` behavior.

## Test/Build Signals

- Key observable outputs are `"NOTFOUND"` defaulting, list serialization for `COMPONENTS`, and CMP0217-dependent handling of `MACROS`.
- Argument-count errors are explicit failure cases suitable for command tests.
