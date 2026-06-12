# Research: sources/coccinelle/globals/regexp_str.ml

## Purpose
This module implements the regexp abstraction using OCaml’s `Str` library only. It is the simpler fallback backend when PCRE syntax is unavailable or disabled.

## Important APIs/Data Structures
- `type regexp = Str.regexp`
- `pcre_support = ref false`
- `regexp` and `string_match`

## Control Flow
`regexp` directly compiles a `Str.regexp`. `string_match` searches from position 0 and returns `true` if a match exists, `false` on exceptions.

## Dependencies
It depends only on `Str`.

## Integration Points
`enter.ml` can force this backend semantics with `--ocaml-regexps` by clearing `Regexp.pcre_support`. This implementation represents the lowest-common-denominator regex behavior for environments without PCRE support.

## Risks
`Str` syntax and matching semantics differ from PCRE, so some semantic patch constraints may behave differently under this backend. Error handling collapses all exceptions to `false`, which hides malformed-regexp versus no-match distinctions at match time.

## Test/Build Signals
Build requirements are lighter than the PCRE backend. Runtime validation should compare expected constraint behavior under `Str` syntax.
