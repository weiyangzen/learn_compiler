# Research: sources/cmake/Source/cmGetPropertyCommand.cxx

## Purpose

This file implements the generic `get_property()` command. It is the broad property query frontend for global, directory, target, file set, source file, test, variable, cache, and install scopes, and it also supports metadata queries such as `DEFINED`, `SET`, `BRIEF_DOCS`, and `FULL_DOCS`.

## Important APIs And Data Structures

- `cmGetPropertyCommand(args, status)`: main parser and dispatcher.
- `OutType`: distinguishes value retrieval from `DEFINED`, `SET`, and documentation queries.
- Scope-specific handlers: `HandleGlobalMode`, `HandleDirectoryMode`, `HandleTargetMode`, `HandleFileSetMode`, `HandleSourceMode`, `HandleTestMode`, `HandleVariableMode`, `HandleCacheMode`, `HandleInstallMode`.
- `GetPropertyCommand::GetSourceFilePropertyGENERATED`: shared helper for special `GENERATED` behavior.
- `StoreResult`: normalizes value-versus-set semantics when writing the output variable.

## Control Flow

The command first validates the scope token and then parses a flexible option grammar: `PROPERTY <name>` is mandatory, while some scopes accept extra selectors like `TARGET` for file sets, `DIRECTORY` or `TARGET_DIRECTORY` for source files, and `DIRECTORY` for tests. Documentation and existence queries bypass normal property retrieval and operate directly on property definitions from `cmState`.

For ordinary property reads, the code dispatches to a scope-specific handler. Each handler validates whether a scope name is required, resolves the underlying object, and returns either the property value or an error. Source-file scope has special `GENERATED` handling under CMP0163, using global-generator knowledge of generated files before falling back to source-file property lookup. Install scope routes through `cmInstalledFile`.

## Dependencies

This implementation depends on `cmExecutionStatus`, `cmFileSet`, `cmInstalledFile`, `cmMakefile`, `cmPropertyDefinition`, `cmSetPropertyCommand`, `cmSourceFile`, `cmTarget`, `cmTest`, `cmState`, `cmPolicies`, and `cmSystemTools`.

## Integration Points

- Reuses validation helpers from `cmSetPropertyCommand` for file-set, source-file, and test directory scopes.
- Reads property definitions and cache state from `cmState`.
- Consults `cmGlobalGenerator` and `cmInstalledFile` for generated-file and install-scope behavior.

## Risks

- This command has the widest scope surface, so argument parsing mistakes can silently redirect a request to the wrong handler.
- Source-file behavior is policy-sensitive and uses directory-resolution helpers, making it easy to differ across old/new policy modes.
- The `SET` and value modes intentionally differ in how missing values are represented, which callers may misuse.

## Test/Build Signals

- Command tests should cover every scope, especially file-set, source-file, test, and install scopes where extra selectors apply.
- Observable failure cases include invalid scope names, missing `PROPERTY`, nonexistent targets/tests/directories, and malformed scope-specific options.
- Policy-sensitive `GENERATED` behavior under CMP0163 and documentation queries via `BRIEF_DOCS`/`FULL_DOCS` are important compatibility checks.
