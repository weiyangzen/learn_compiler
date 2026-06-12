# Research: sources/coccinelle/parsing_cocci/get_constants2.mli

## Purpose
This interface exposes the constant-extraction contract used by parser-side optimization code. It publishes the boolean formula type used internally and the `get_constants` entrypoint that returns scanner-ready query data.

## Important APIs/data structures
- `type combine = And | Or | Not | Elem | False | True`: exported formula language for constant requirements.
- `dep2c : combine -> string`: renders formulas for diagnostics.
- `get_constants : Ast_cocci.rule list -> ... -> (string list option * string list option * (Str.regexp * Str.regexp list * string list) option * combine option)`: returns, in order:
  - a grep-oriented flat word list,
  - a non-grep scanner query list,
  - a cocci-grep/git-grep package containing a broad regexp, clause regexps, and git-grep string clauses,
  - an optional raw `combine` formula for idutils.

## Control flow
The interface itself contains no control flow, but its signature implies a pipeline:
1. callers provide parsed rules,
2. plus dependency metadata for negated/positive metavariables,
3. plus virtual-rule names,
4. and receive several derived query forms from one analysis pass.

## Dependencies
- Depends on `Ast_cocci` types for rules and metavariable names.
- Depends on `Str.regexp` in the public return type, which couples callers to OCaml regexp values.

## Integration points
- Any caller choosing a scanning backend can branch on the returned tuple instead of recomputing constants.
- Exporting `combine` allows downstream code to inspect or cache raw formulas, not only rendered scanner queries.
- The explicit metavariable/dependency argument shape indicates coordination with rule-dependency analysis elsewhere in parsing.

## Risks
- The returned tuple is positional and heterogeneous, so misuse by callers is easy without wrapper records.
- Exposing `combine` publicly makes future representation changes harder.
- Because `Str.regexp` is part of the signature, alternate regexp implementations cannot be swapped in transparently.

## Test/build signals
- The `.mli` forces the implementation to preserve the exact return structure and exported constructors at compile time.
- Any mismatch between generated scanner artifacts and caller expectations will surface as type errors or runtime tuple misuse rather than interface ambiguity.
