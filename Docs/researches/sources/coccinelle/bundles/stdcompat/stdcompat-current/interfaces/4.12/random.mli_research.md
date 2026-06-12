# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.12/random.mli

## Purpose
Provides pseudo-random state management, generators for multiple domains, and distribution helpers.

The signature declares 0 type definition(s), 0 exception(s), 1 nested module or module-type item(s), 12 value/external entry point(s), and 0 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `State` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `init` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `full_init` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `int` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `int32` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `float` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `bool` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `bits` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.

## Control Flow
A mutable generator state produces values on demand; callers may use the global state or explicit local states to separate random streams.

## Dependencies
- Cross-module references to `Int32`.
- Cross-module references to `Int64`.
- Cross-module references to `Nativeint`.
- Cross-module references to `State`.
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.12` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.

## Risks
- Pseudo-random generation is deterministic per state and can be accidentally shared across tests or threads.
- Distribution helpers are only as good as seeding and caller expectations around uniformity.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.12/random.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.12` surface expected by `stdcompat`.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
