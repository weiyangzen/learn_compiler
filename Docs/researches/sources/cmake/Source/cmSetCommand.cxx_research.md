# Research: sources/cmake/Source/cmSetCommand.cxx

## Purpose
Implements the CMake `set()` command for normal variables, environment variables, and cache entries, including modern `CACHE{}` syntax.

## Important APIs/data structures
Main API is `cmSetCommand`. It uses `cmExecutionStatus`, `cmMakefile`, `cmState`, `cmList`, `cmArgumentParser`, and `cmDiagnostics`. The file also defines the local `setENV` helper and a parser result type for `CACHE{}` options.

## Control flow
The command first validates that at least one argument exists. It then branches by variable syntax: `ENV{}` updates process environment with compatibility handling for empty values on Windows; `CACHE{}` parses `TYPE`, `HELP`, `FORCE`, and required `VALUE`; legacy `set(VAR)` and `set(VAR PARENT_SCOPE)` remove or raise scope; the remaining legacy forms parse `CACHE`, `FORCE`, and `PARENT_SCOPE` suffixes, join remaining values with `cmList`, and either write normal variables or cache definitions depending on mode and existing cache state.

## Dependencies
Depends on `cmSystemTools` for environment mutation, `cmState` for cache lookup and entry typing, `cmRange` and `cmList` for argument slicing, and `cmDiagnostics` for author warnings.

## Integration points
`set()` is one of the core interpreter commands, so this file integrates directly with variable scoping, cache persistence, environment mutation, and parent-scope propagation.

## Risks
The implementation carries significant backward-compatibility logic. Cache behavior depends on existing entry types and `FORCE`, while environment handling deliberately preserves historic Windows empty-value semantics. The command also mixes old and new signatures, which makes argument-order regressions easy.

## Test/build signals
The explicit branching around `ENV{}`, `CACHE{}`, legacy cache syntax, and parent scope is the strongest signal for scenario-based regression coverage.
