# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/referenceInterpreter.mli

## Purpose
This interface exposes Menhir’s reference LR interpreter plus an internal-facing API for validating error paths against expected failure states.

## Important APIs/Data Structures
- `interpret` takes a trace flag, start nonterminal, lexer, and lexbuf, and returns `cst option`.
- `spurious_reduction`, `target`, and `check_error_path_outcome` describe the richer error-path analysis result space.
- `check_error_path` runs over a concrete list of `Terminal.t`.

## Control Flow
- Interface-only file; the contracts make a clear distinction between normal interpretation and error-path validation.
- `check_error_path_outcome` enumerates all expected terminal states: past-end input, early error, unexpected accept, or successful detection of the targeted error state.

## Dependencies
- Depends on `Grammar`, `Cst`, `Lexing`, `Terminal`, `Lr1`, and `Production` types.
- Sits at the boundary between parser engine internals and higher-level analysis tools.

## Integration Points
- Consumers can use `interpret` as a trusted executable semantics for the current automaton.
- Error-analysis tools can use `check_error_path` without linking against engine implementation details directly.

## Risks
- The interface exposes fairly implementation-specific error categories, so downstream code may become coupled to current engine behavior.
- `cst option` is coarse-grained for normal interpretation; callers needing diagnostics beyond success/failure must use other channels.

## Test/Build Signals
- The richer error-checking types are a signal that this module supports automated validation of parser diagnostics and not just interactive interpretation.
