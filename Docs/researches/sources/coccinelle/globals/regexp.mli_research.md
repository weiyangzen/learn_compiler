# Research: sources/coccinelle/globals/regexp.mli

## Purpose
This interface abstracts regular-expression support behind a backend-independent API, allowing Coccinelle to use either PCRE2-backed regexes or OCaml `Str`.

## Important APIs/Data Structures
- Abstract `type regexp`
- `pcre_support : bool ref`
- `regexp : string -> regexp`
- `string_match : regexp -> string -> bool`

## Control Flow
The contract is intentionally minimal: compile a string to an abstract regexp and test whether it matches a target string.

## Dependencies
The interface is designed so the rest of the codebase does not depend on the concrete regex backend.

## Integration Points
`enter.ml` toggles `Regexp.pcre_support` through `--ocaml-regexps`. Constraint parsing and matching code can use this abstract API without backend branching.

## Risks
The mutable `pcre_support` setting means the same process can change regex semantics at runtime, which can affect pattern interpretation and compatibility.

## Test/Build Signals
Runtime validation should include both default PCRE-enabled behavior and the `Str` fallback path.
