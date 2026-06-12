# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.13/weak.mli

## Purpose
Exposes weak arrays and weak hash-consing/flyweight helpers whose contents do not keep values alive.

The signature declares 1 type definition(s), 0 exception(s), 2 nested module or module-type item(s), 8 value/external entry point(s), and 0 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `create` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `set` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `get` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `get_copy` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `check` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `fill` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `Make` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `S` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type !'a t`.

## Control Flow
Weak arrays and weak hash-consing structures are mutated imperatively, but successful retrieval depends on whether the garbage collector has retained the referenced value.

## Dependencies
- Cross-module references to `H`.
- Cross-module references to `Hashtbl`.
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.13` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.
- Functorized signatures make this module an integration boundary: user code supplies comparison or hashing modules, then consumes the returned specialized container implementation.

## Risks
- Entries can disappear after GC cycles without explicit removal by the caller.
- Weak hash-consing helpers depend on stable hashing/equality plus non-obvious lifetime behavior.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.13/weak.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.13` surface expected by `stdcompat`.
- Functor and module-type items imply compile-time contract checks: downstream builds will fail early if supplied comparison, hashing, or callback modules do not satisfy the signature.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
