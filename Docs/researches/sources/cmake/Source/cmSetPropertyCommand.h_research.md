# Research: sources/cmake/Source/cmSetPropertyCommand.h

## Purpose
Declares the `set_property()` command handler and exposes reusable helper routines for source-file, file-set, and test scope validation.

## Important APIs/data structures
The header exports `cmSetPropertyCommand`, the `SetPropertyCommand` helper namespace, `PropertyOp`, and utility functions for scope resolution, source-file path absolutization, and `GENERATED` property validation.

## Control flow
The helper API reveals the implementation structure: parse command arguments, validate scope-specific options, normalize paths, then apply property operations. `PropertyOp` exists specifically to distinguish set/remove/append variants when validating `GENERATED`.

## Dependencies
Forward-declares `cmMakefile`, `cmExecutionStatus`, `cmSourceFile`, and `cmTarget`, keeping the public header lighter than the implementation file.

## Integration points
Other command implementations, notably `cmSetSourceFilesPropertiesCommand`, rely on these helpers rather than reimplementing scope validation.

## Risks
Because helper routines are shared across commands, changing their semantics has broader impact than changing `set_property()` alone. The interface also exposes policy-sensitive generated-file behavior as a reusable primitive.

## Test/build signals
The extracted helper namespace is itself a signal that these routines represent stable, cross-command behavior worth targeted regression coverage.
