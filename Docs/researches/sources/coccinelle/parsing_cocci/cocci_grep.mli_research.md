# Research: sources/coccinelle/parsing_cocci/cocci_grep.mli

## Purpose
`cocci_grep.mli` publishes the small text-search API used for regex-based filtering and clause splitting. It marks this module as a utility layer, not part of the AST conversion surface.

## Important APIs/Data Structures
The interface exports `interpret : (Str.regexp * Str.regexp list) -> string -> bool` and `split : string list list -> string list list`. The types show two distinct responsibilities: file interpretation against compiled regexes and structural transformation of list-based clause formulas.

## Control Flow
The signatures imply that `interpret` is a yes/no predicate over a file, while `split` rewrites a formula into a different grouping without changing the atom representation. There is no state object or callback surface, so both functions are intended as direct helpers.

## Dependencies
The only explicit dependency is `Str.regexp`. No AST types or parser-specific structures leak into the public API.

## Integration Points
Callers that already compiled regexes can use `interpret` as a prefilter before deeper semantic work. `split` appears intended for preparatory manipulation of clause sets, likely by code building or simplifying grep patterns.

## Risks
The interface does not explain the exact meaning of the `(big_regexp, regexps)` pair or the invariants expected by `split`, so consumers need external knowledge or source inspection to use it correctly. That is a documentation risk more than a type risk.

## Test/Build Signals
The narrow API suggests lightweight build impact. Behavior tests should lock down the intended meaning of the regex pair and ensure `split` preserves atoms while changing grouping predictably.
