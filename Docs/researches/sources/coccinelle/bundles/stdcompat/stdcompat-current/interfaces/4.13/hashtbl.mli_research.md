# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.13/hashtbl.mli

## Purpose
Exposes mutable hash tables, functorized specializations, seeded hashing variants, and sequence conversions.

The signature declares 2 type definition(s), 0 exception(s), 6 nested module or module-type item(s), 29 value/external entry point(s), and 0 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `create` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `add` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `remove` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `find` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `find_opt` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `replace` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `iter` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `of_seq` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type (!'a, !'b) t`, `type statistics`.

## Control Flow
Control is imperative around create/add/remove/find/update operations, with iteration/fold/sequence exports traversing the current bucket structure and functors specializing the hashing logic.

## Dependencies
- Cross-module references to `H`.
- Cross-module references to `Seq`.
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.13` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.
- Functorized signatures make this module an integration boundary: user code supplies comparison or hashing modules, then consumes the returned specialized container implementation.
- Sequence conversion functions provide a bridge to lazy pipelines, allowing callers to move between container APIs and `Seq.t`-based processing.

## Risks
- Mutation plus hashing discipline can lead to stale lookups if keys change after insertion.
- Iteration order is unspecified and randomization or cleanup behavior can affect reproducibility.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.13/hashtbl.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.13` surface expected by `stdcompat`.
- Functor and module-type items imply compile-time contract checks: downstream builds will fail early if supplied comparison, hashing, or callback modules do not satisfy the signature.
- Sequence conversion functions are a useful regression signal: they exercise traversal order and allocation boundaries without requiring knowledge of hidden representations.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
