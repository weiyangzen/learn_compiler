# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/General.ml

## Purpose
Provides small reusable list and lazy-stream helpers used by parser inspection code.

## Important APIs/data structures
List helpers are `take`, `drop`, `uniq`, and `weed`. Stream support is `type 'a stream = 'a head Lazy.t` with `Nil` and `Cons`, plus `length` and right fold `foldr`.

## Control flow
`take` and `add`-style helpers preserve physical sharing when possible, which reduces allocation for unchanged prefixes. `weed` sorts then de-duplicates. Stream consumers force laziness recursively.

## Dependencies
Uses only the OCaml standard library and `Lazy`.

## Integration points
`Engine.ml` uses the stream type for deprecated stack inspection. Other analyses can use `weed` and stream folds without pulling in heavier modules.

## Risks
`uniq1` falls back to the global `compare` when duplicate elements are encountered, even though the caller passes `cmp`; that is intentional in this historical code but couples behavior to polymorphic comparison. Stream functions are recursive and can overflow on very deep streams.

## Test/build signals
No explicit tests. Breakage would usually appear as type errors in stack-inspection consumers or as behavioral mismatches in callers expecting de-duplication.
