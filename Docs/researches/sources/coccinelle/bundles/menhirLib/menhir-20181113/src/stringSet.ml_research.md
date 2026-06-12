# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/stringSet.ml

## Purpose
This module specializes `Set.Make(String)` and adds a small constructor helper for building sets from lists.

## Important APIs/Data Structures
- It includes the full `Set.Make(String)` implementation.
- The added API is `of_list : elt list -> t`.

## Control Flow
- `of_list` folds `add` rightward over the input list, constructing a deduplicated set.

## Dependencies
- Depends only on `Set.Make(String)` and `List.fold_right`.

## Integration Points
- It is the natural companion to `StringMap`, and is used by settings, reachability, and grammar-domain filtering code.
- `StringSet` values commonly stand for sets of grammar symbols or ignored tokens.

## Risks
- `of_list` loses input ordering by design because set ordering follows string comparison, not insertion order.

## Test/Build Signals
- The implementation is intentionally minimal; correctness depends almost entirely on the standard library set semantics.
