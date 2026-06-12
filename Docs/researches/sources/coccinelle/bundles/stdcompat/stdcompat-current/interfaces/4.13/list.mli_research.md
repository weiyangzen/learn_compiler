# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.13/list.mli

## Purpose
Exposes singly linked list traversal, transformation, search, splitting, sorting, and sequence conversion helpers.

The signature declares 1 type definition(s), 0 exception(s), 0 nested module or module-type item(s), 62 value/external entry point(s), and 0 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `length` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `hd` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `tl` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `map` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `fold_left` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `fold_right` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `filter` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `sort` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type 'a t`.

## Control Flow
Most functions recurse structurally over the head/tail shape of the list, with folds/iterators invoking caller callbacks for each element in order.

## Dependencies
- Cross-module references to `Either`.
- Cross-module references to `Seq`.
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.13` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.
- Sequence conversion functions provide a bridge to lazy pipelines, allowing callers to move between container APIs and `Seq.t`-based processing.

## Risks
- Many helpers allocate new lists or recurse structurally, which matters on large inputs.
- Partial functions such as head/tail access or split-like operations may raise on malformed inputs.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.13/list.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.13` surface expected by `stdcompat`.
- Sequence conversion functions are a useful regression signal: they exercise traversal order and allocation boundaries without requiring knowledge of hidden representations.
- The file is a pure signature surface with no inline implementation clues, so confidence must come from downstream type-checking and behavioral tests of modules that implement or wrap it.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
