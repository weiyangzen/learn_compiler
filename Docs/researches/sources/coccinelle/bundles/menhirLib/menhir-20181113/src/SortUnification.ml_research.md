# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/SortUnification.ml

## Purpose
This module instantiates the generic first-order unifier for Menhir's sort language and adds conversions and pretty-printing specific to grammar sorts.

## Important APIs/Data Structures
- `type 'a structure = Arrow of 'a list` models sort constructors of the form `(s1, ..., sn) -> *`.
- `include Unifier.Make(S)` provides `variable`, `fresh`, `structure`, `unify`, and `decode`.
- `star` and `arrow` are sort constructors over unification variables.
- `ground` and `unground` convert between inferred sorts and `GroundSort.sort`.
- `print` renders sorts with memoized variable names.

## Control Flow
The file first defines the shallow sort signature `S`, then plugs it into `Unifier.Make`. The remaining functions are thin adapters: `domain` peeks at arrow arguments, `ground` replaces unification variables with `*`, `unground` rebuilds internal syntax from ground sorts, and `print` recursively formats arrow domains with generated variable names.

## Dependencies
It depends on the generic `Unifier` functor, `GroundSort`, `Memoize`, `Misc.postincrement`, `Buffer`, and basic list iteration.

## Integration Points
`SortInference` uses `star`, `arrow`, `domain`, `unify`, `decode`, and `print` directly. The exposed `sort = term` alias lets callers treat decoded unification results as Menhir sort syntax.

## Risks
`domain` is intentionally unsafe if called before a variable is known to carry an arrow. `ground` erases unresolved variables to `*`, which is correct for Menhir's downstream consumers but loses precision by design.

## Test/Build Signals
Regression tests should check unification of matching arities, rejection of mismatched arrows, round-trips between `ground` and `unground`, and stable human-readable printing for nested sorts.
