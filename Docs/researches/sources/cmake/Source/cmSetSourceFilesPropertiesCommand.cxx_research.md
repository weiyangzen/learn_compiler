# Research: sources/cmake/Source/cmSetSourceFilesPropertiesCommand.cxx

## Purpose
Implements `set_source_files_properties()`, including legacy property syntax and newer directory-targeted source-file scope handling.

## Important APIs/data structures
The public entry point is `cmSetSourceFilesPropertiesCommand`; the main worker is the local `RunCommandForScope`. It reuses `SetPropertyCommand` helpers for directory/target-directory resolution and `GENERATED` validation.

## Control flow
The command splits input into source file names and option/property tokens, collecting optional `DIRECTORY` and `TARGET_DIRECTORY` scopes before the property section. It validates and resolves the effective makefile scopes, normalizes file paths to absolute form when needed, and invokes `RunCommandForScope` for each scope. The worker converts old-style keywords like `ABSTRACT`, `GENERATED`, `WRAP_EXCLUDE`, `COMPILE_FLAGS`, and `OBJECT_DEPENDS` into property pairs, merges any `PROPERTIES` block, then looks up or creates each source file and applies the properties.

## Dependencies
Uses `cmExecutionStatus`, `cmMakefile`, `cmSourceFile`, `cmSetPropertyCommand`, `cmStringAlgorithms`, and small algorithm helpers from `cmext`.

## Integration points
Shares scope and generated-file semantics with `set_property(SOURCE ...)`, but keeps the older source-files-properties command syntax alive as a separate entry point.

## Risks
This command supports both old and new syntaxes, which complicates parsing and error handling. Applying properties across multiple directory scopes can create or mutate multiple `cmSourceFile` instances for the same textual input, depending on path normalization and makefile lookup.

## Test/build signals
Strong candidates for tests are old-style option translation, odd/even argument failures, directory-target scope validation, and `GENERATED` interactions delegated through `SetPropertyCommand`.
