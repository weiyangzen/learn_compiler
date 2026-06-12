# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.14/atomic.mli

## Purpose
Wraps lock-free mutable cells used for concurrent coordination and compare-and-swap style updates.

The signature declares 1 type definition(s), 0 exception(s), 0 nested module or module-type item(s), 8 value/external entry point(s), and 0 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `make` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `get` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `set` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `exchange` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `compare_and_set` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `fetch_and_add` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `incr` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `decr` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type !'a t`.

## Control Flow
Every operation targets a single mutable cell. Reads and writes are constant-time, while compare-and-set and fetch-and-add express retry-friendly synchronization points for higher-level algorithms.

## Dependencies
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.14` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.

## Risks
- Correctness depends on comparing exactly the expected previous value; stale expectations lead to lost updates.
- The API is intentionally tiny, so callers must still reason about memory ordering at the design level.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.14/atomic.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.14` surface expected by `stdcompat`.
- The file is a pure signature surface with no inline implementation clues, so confidence must come from downstream type-checking and behavioral tests of modules that implement or wrap it.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
