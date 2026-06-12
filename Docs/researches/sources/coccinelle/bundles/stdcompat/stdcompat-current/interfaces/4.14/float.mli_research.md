# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.14/float.mli

## Purpose
Declares floating-point constants, arithmetic/comparison helpers, and classification or conversion routines for `float`.

The signature declares 2 type definition(s), 0 exception(s), 2 nested module or module-type item(s), 75 value/external entry point(s), and 48 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `Array` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `ArrayLabels` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `zero` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `one` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `minus_one` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `neg` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `add` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `sub` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type fpclass`, `type t`.
- The file exposes 48 `external` binding(s), signaling direct coupling to runtime primitives or C-backed support rather than pure signature-level code alone.

## Control Flow
The module is dominated by pure arithmetic/comparison/conversion calls, with parsing and formatting acting as boundary crossings to text.

## Dependencies
- Cross-module references to `Seq`.
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.14` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.

## Risks
- Rounding, NaN propagation, and architecture-dependent formatting/parsing details can surprise callers.
- Comparisons involving NaN do not obey total-order intuition unless explicit helpers are used.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.14/float.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.14` surface expected by `stdcompat`.
- `float.mli` exposes `external` declarations, so successful builds depend on matching runtime/compiler support for those primitives.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
