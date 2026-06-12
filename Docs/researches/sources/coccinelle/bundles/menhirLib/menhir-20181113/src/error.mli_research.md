# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/error.mli

## Purpose
Specifies Menhir’s shared diagnostic API for logging, warnings, fatal errors, and delayed grouped errors.

## Important APIs/Data Structures
- `enable`, `disable`.
- `logG`, `logA`, `logC`.
- `error`, `errorp`, `warning`.
- Abstract `category` plus `new_category`, `signal`, `exit_if`.
- `grammatical_error` and `grammar_warning`.

## Control Flow
The interface reveals two reporting styles: immediate termination via `error` and deferred failure via `signal` plus `exit_if`.

## Dependencies
Uses `Positions.positions` and polymorphic format strings, making it easy for callers to attach source locations.

## Integration Points
This is the common reporting surface used across parsing, grammar analysis, and code generation phases.

## Risks
The API is intentionally side-effectful and process-oriented; callers cannot recover from `error`.

## Test/Build Signals
Compile-time signature checks are strong because of the rich format-string types. Runtime behavior is validated by command-line diagnostics.
