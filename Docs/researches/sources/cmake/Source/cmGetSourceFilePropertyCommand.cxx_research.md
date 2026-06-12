# Research: sources/cmake/Source/cmGetSourceFilePropertyCommand.cxx

## Purpose

This file implements `get_source_file_property()`. It is the source-file-specific property query command, including directory-scoped resolution helpers and special policy-sensitive handling for the `GENERATED` property.

## Important APIs And Data Structures

- `cmGetSourceFilePropertyCommand(args, status)`: command entry point.
- Shared helper declaration `GetPropertyCommand::GetSourceFilePropertyGENERATED`.
- Uses `SetPropertyCommand::HandleAndValidateSourceFileDirectoryScopes` and `MakeSourceFilePathAbsoluteIfNeeded` for scope handling.

## Control Flow

The command accepts either three arguments or five when `DIRECTORY` or `TARGET_DIRECTORY` is provided. It parses those selectors, resolves the corresponding directory makefile list through shared helpers, and determines whether source paths should be forced absolute.

When the requested property is `GENERATED` and CMP0163 is effectively `NEW`, the command bypasses ordinary source-file property lookup and instead checks globally known generated-file status in binary and source directories. Otherwise it resolves the source file, creating it only for `LOCATION` lookups, and returns the user-facing property value. Missing properties resolve to `NOTFOUND` rather than a hard error.

## Dependencies

Depends on `cmExecutionStatus`, `cmMakefile`, `cmPolicies`, `cmSetPropertyCommand`, `cmSourceFile`, `cmValue`, and string-view utilities.

## Integration Points

- Shares source-file scope parsing logic with the generic `get_property()` implementation.
- Reads source files from the selected directory scope but writes the result into the original caller's makefile scope.

## Risks

- Directory scoping is easy to misuse; different scope selectors can change which `cmSourceFile` instance is queried.
- `LOCATION` is special because it can create a source file as a side effect.
- `GENERATED` behavior changes under CMP0163, so compatibility tests matter.

## Test/Build Signals

- Regression coverage should include plain lookups, `DIRECTORY` and `TARGET_DIRECTORY` selectors, `LOCATION` creation, and policy-dependent `GENERATED` results.
- The command's `"NOTFOUND"` fallback for missing properties is a stable behavioral signal.
