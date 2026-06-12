# Research: sources/coccinelle/parsing_cocci/id_utils.mli

## Purpose
This interface exposes the idutils-backed candidate-file evaluator for constant formulas.

## Important APIs/data structures
- `interpret : string -> Get_constants2.combine option -> string list option`: takes a source root and an optional constant formula, and returns an optional candidate file list.

## Control flow
The signature implies:
1. callers first compute a `Get_constants2.combine option`,
2. then pass it to this backend,
3. which either produces matching files or declines with `None`.

## Dependencies
- Publicly depends on `Get_constants2.combine`, so callers and this module share the same formula representation.

## Integration points
- This is the narrow bridge between constant inference and idutils scanning.
- Using the formula type directly avoids converting through strings before evaluation.

## Risks
- Tight coupling to `Get_constants2.combine` means any formula-type evolution propagates here.
- The optional-return contract does not distinguish “no query”, “index missing”, and “tool failure”.

## Test/build signals
- Compile-time type checking ensures alignment with the exported constant formula representation.
- Runtime validation is expected through scanner integration and idutils environment setup, not from this interface alone.
