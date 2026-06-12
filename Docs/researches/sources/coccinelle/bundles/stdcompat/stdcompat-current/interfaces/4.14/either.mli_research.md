# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.14/either.mli

## Purpose
Introduces a sum type for values that can be one of two branches and the basic destructuring helpers around it.

The signature declares 1 type definition(s), 0 exception(s), 0 nested module or module-type item(s), 14 value/external entry point(s), and 0 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `left` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `right` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `is_left` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `is_right` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `find_left` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `find_right` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `map_left` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `map_right` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type ('a, 'b) t`.

## Control Flow
Callers branch explicitly on the left/right constructor and typically forward one branch or map both branches in higher-level code.

## Dependencies
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.14` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.

## Risks
- Consumers must handle both branches consistently; partial pattern matching recreates exception-style failure.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.14/either.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.14` surface expected by `stdcompat`.
- The file is a pure signature surface with no inline implementation clues, so confidence must come from downstream type-checking and behavioral tests of modules that implement or wrap it.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
