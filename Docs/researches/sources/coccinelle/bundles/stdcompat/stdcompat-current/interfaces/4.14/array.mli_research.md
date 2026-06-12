# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.14/array.mli

## Purpose
Exposes the mutable fixed-size sequence API, including indexed access, bulk operations, traversals, and sort/search helpers.

The signature declares 1 type definition(s), 0 exception(s), 1 nested module or module-type item(s), 45 value/external entry point(s), and 8 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `length` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `get` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `set` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `make` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `init` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `append` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `map` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `sort` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type 'a t`.
- The file exposes 8 `external` binding(s), signaling direct coupling to runtime primitives or C-backed support rather than pure signature-level code alone.

## Control Flow
Most functions are direct indexed operations or full-array traversals. Creation helpers allocate eagerly, while iterators, mappers, and sort/search routines drive callback or comparator execution over the array contents.

## Dependencies
- Cross-module references to `Seq`.
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.14` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.
- Sequence conversion functions provide a bridge to lazy pipelines, allowing callers to move between container APIs and `Seq.t`-based processing.

## Risks
- Indexed access and slicing functions can raise on invalid bounds.
- Mutation, blits, and unsafe primitives can introduce aliasing or memory-safety assumptions into callers.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.14/array.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.14` surface expected by `stdcompat`.
- `array.mli` exposes `external` declarations, so successful builds depend on matching runtime/compiler support for those primitives.
- Sequence conversion functions are a useful regression signal: they exercise traversal order and allocation boundaries without requiring knowledge of hidden representations.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
