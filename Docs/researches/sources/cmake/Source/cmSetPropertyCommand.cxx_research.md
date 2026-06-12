# Research: sources/cmake/Source/cmSetPropertyCommand.cxx

## Purpose
Implements the general `set_property()` command across global, directory, target, file-set, source-file, test, cache, and install scopes.

## Important APIs/data structures
The file centers on `cmSetPropertyCommand` plus many scope helpers: validation/lookup helpers under `SetPropertyCommand` and mode handlers such as `HandleGlobalMode`, `HandleTargetMode`, `HandleSourceMode`, `HandleCacheMode`, and `HandleInstallMode`. Important data includes parsed name sets, property name/value, append/remove flags, and directory/target scope context for source files and tests.

## Control flow
The command parses the leading scope, then walks remaining arguments with a small state machine that collects names, `PROPERTY`, value text, append/remove modes, and scope-specific options like `TARGET`, `DIRECTORY`, or `TARGET_DIRECTORY`. After validating that a property name exists, it dispatches by scope to a specialized handler. Those handlers resolve the concrete object(s), apply append/set/remove behavior, and perform special validation for cases like alias/symbolic targets, cache property whitelists, and the `GENERATED` source-file property under policies `CMP0118` and `CMP0163`.

## Dependencies
Depends broadly on interpreter and model types: `cmMakefile`, `cmTarget`, `cmFileSet`, `cmSourceFile`, `cmTest`, `cmInstalledFile`, `cmGlobalGenerator`, `cmState`, `cmProperty`, `cmPolicies`, `cmDiagnostics`, `cmListFileBacktrace`, `cmSystemTools`, and `cmake`.

## Integration points
This command is a major integration hub touching nearly every mutable property-bearing object in the CMake model. `cmSetSourceFilesPropertiesCommand` also reuses its scope and `GENERATED` validation helpers.

## Risks
This file is large and highly branchy, so argument-order regressions or scope-specific validation bugs can be hard to spot. Source/test directory scoping depends on global-generator makefile lookup. Cache handling restricts valid property names, and the `GENERATED` property has policy-sensitive semantics that intentionally differ between old, warn, and new modes.

## Test/build signals
The code’s structure strongly suggests table-style tests by scope plus explicit coverage for directory-targeted source/test scopes, append vs append-string behavior, alias/symbolic target rejection, cache property validation, and policy-driven `GENERATED` semantics.
