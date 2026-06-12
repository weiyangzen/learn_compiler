# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.13/ephemeron.mli

## Purpose
Defines ephemeron tables and key-sensitive storage where reachability semantics matter to the garbage collector.

The signature declares 0 type definition(s), 0 exception(s), 6 nested module or module-type item(s), 0 value/external entry point(s), and 0 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `S` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `SeededS` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `K1` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `K2` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `Kn` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `GenHashTable` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.

## Control Flow
Lookup, insertion, and cleanup are imperative table operations, but element retention is ultimately mediated by the garbage collector rather than by explicit traversal alone.

## Dependencies
- Cross-module references to `H`.
- Cross-module references to `H1`.
- Cross-module references to `H2`.
- Cross-module references to `Hashtbl`.
- Cross-module references to `Seq`.
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.13` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.
- Functorized signatures make this module an integration boundary: user code supplies comparison or hashing modules, then consumes the returned specialized container implementation.

## Risks
- Reachability-sensitive behavior is subtle and depends on GC timing rather than explicit control flow.
- Tables can appear to lose entries when keys become unreachable.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.13/ephemeron.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.13` surface expected by `stdcompat`.
- Functor and module-type items imply compile-time contract checks: downstream builds will fail early if supplied comparison, hashing, or callback modules do not satisfy the signature.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
