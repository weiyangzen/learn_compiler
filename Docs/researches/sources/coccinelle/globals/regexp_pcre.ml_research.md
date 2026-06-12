# Research: sources/coccinelle/globals/regexp_pcre.ml

## Purpose
This module implements the `Regexp` abstraction using a mixed representation that supports PCRE2 by default and `Str` as a fallback, while preserving comparability of compiled regex references.

## Important APIs/Data Structures
- `type regexp = Pcre of int | Str of Str.regexp`
- `pcre_table` and `pcre_ctr` map comparable integer handles to real PCRE2 regex values.
- `pcre_support` toggles backend choice.
- `regexp` compiles and stores regexes.
- `string_match` executes either `Pcre2.pmatch` or `Str.search_forward`.

## Control Flow
When `pcre_support` is true, `regexp` allocates a fresh integer ID, compiles the PCRE2 regexp, stores it in `pcre_table`, and returns `Pcre id`. Otherwise it returns a plain `Str` regexp. `string_match` resolves the integer handle back to the compiled PCRE2 value or runs the `Str` matcher directly.

## Dependencies
It depends on `Pcre2`, `Str`, and `Hashtbl`. The integer indirection exists because PCRE regex values are not comparable but must survive in data structures that rely on comparison.

## Integration Points
This backend satisfies the abstract `Regexp` interface used elsewhere in the engine. The comment explicitly ties the design to rule-element constraints and binding comparison in matching.

## Risks
The global table grows monotonically and is never cleared here, so long-lived processes could accumulate compiled regexes. Backend switching at runtime changes semantics and may affect existing expectations about regex syntax.

## Test/Build Signals
Build success requires PCRE2 bindings. Runtime validation should cover both successful compilation and matching, plus the fallback path when `pcre_support` is disabled.
