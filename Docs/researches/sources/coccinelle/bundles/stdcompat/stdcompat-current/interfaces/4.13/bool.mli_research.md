# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.13/bool.mli

## Purpose
Provides the boolean type alias plus comparison, conversion, and minimal utility functions for boolean values.

The signature declares 1 type definition(s), 0 exception(s), 0 nested module or module-type item(s), 8 value/external entry point(s), and 2 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `not` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `equal` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `compare` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `to_int` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `to_float` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `to_string` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type t`.
- The file exposes 2 `external` binding(s), signaling direct coupling to runtime primitives or C-backed support rather than pure signature-level code alone.

## Control Flow
The module exposes only direct value-level helpers, so control flow is simple and caller-driven.

## Dependencies
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.13` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.

## Risks
- Risk is low, but conversion/comparison helpers can still encode inconsistent conventions in higher layers.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.13/bool.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.13` surface expected by `stdcompat`.
- `bool.mli` exposes `external` declarations, so successful builds depend on matching runtime/compiler support for those primitives.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
