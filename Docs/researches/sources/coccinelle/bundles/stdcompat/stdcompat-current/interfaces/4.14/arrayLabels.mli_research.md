# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.14/arrayLabels.mli

## Purpose
Re-exports the array API with labeled arguments to make mutating and slicing calls more explicit at call sites.

The signature declares 1 type definition(s), 0 exception(s), 1 nested module or module-type item(s), 45 value/external entry point(s), and 8 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `Floatarray` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `length` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `get` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `set` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `make` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `create` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `create_float` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `make_float` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type 'a t`.
- The file exposes 8 `external` binding(s), signaling direct coupling to runtime primitives or C-backed support rather than pure signature-level code alone.

## Control Flow
The control flow mirrors `Array`: eager allocation for constructors, imperative loops for mutation/blit/fill, and callback dispatch for iteration, mapping, folding, and sorting.

## Dependencies
- Cross-module references to `Seq`.
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.14` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.
- Sequence conversion functions provide a bridge to lazy pipelines, allowing callers to move between container APIs and `Seq.t`-based processing.

## Risks
- Labeled arguments improve readability but the same bounds and mutation hazards as `Array` remain.
- Unsafe accessors still bypass normal checks when exposed.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.14/arrayLabels.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.14` surface expected by `stdcompat`.
- `arrayLabels.mli` exposes `external` declarations, so successful builds depend on matching runtime/compiler support for those primitives.
- Sequence conversion functions are a useful regression signal: they exercise traversal order and allocation boundaries without requiring knowledge of hidden representations.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
