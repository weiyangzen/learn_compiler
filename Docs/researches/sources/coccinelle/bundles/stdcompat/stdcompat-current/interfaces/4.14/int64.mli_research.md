# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.14/int64.mli

## Purpose
Declares fixed-width 64-bit integer operations, conversions, bitwise operators, and formatting/parsing helpers.

The signature declares 1 type definition(s), 0 exception(s), 0 nested module or module-type item(s), 43 value/external entry point(s), and 24 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `zero` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `one` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `minus_one` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `neg` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `add` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `sub` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `mul` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `div` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type t`.
- The file exposes 24 `external` binding(s), signaling direct coupling to runtime primitives or C-backed support rather than pure signature-level code alone.

## Control Flow
The flow is the same as `Int32`, but the value domain and conversion boundaries target 64-bit widths.

## Dependencies
- Typed format descriptors (`format`, `format4`, or `format6`)
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.14` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.

## Risks
- 64-bit conversions and parsing can overflow when crossing to smaller integer domains.
- Shift and bitwise helpers require careful signedness expectations.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.14/int64.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.14` surface expected by `stdcompat`.
- `int64.mli` exposes `external` declarations, so successful builds depend on matching runtime/compiler support for those primitives.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
