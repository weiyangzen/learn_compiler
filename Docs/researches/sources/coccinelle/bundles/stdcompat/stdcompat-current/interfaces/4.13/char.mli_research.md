# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.13/char.mli

## Purpose
Provides character classification, escaping, case conversion, and code-point conversion helpers for single-byte characters.

The signature declares 1 type definition(s), 0 exception(s), 0 nested module or module-type item(s), 10 value/external entry point(s), and 2 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `code` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `chr` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `escaped` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `lowercase` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `uppercase` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `lowercase_ascii` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `uppercase_ascii` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `compare` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type t`.
- The file exposes 2 `external` binding(s), signaling direct coupling to runtime primitives or C-backed support rather than pure signature-level code alone.

## Control Flow
Functions are direct conversions or predicates over a single byte-sized value.

## Dependencies
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.13` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.

## Risks
- Character helpers are byte-oriented and can be misapplied to multi-byte Unicode text.
- Conversion from integers must still enforce valid byte ranges.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.13/char.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.13` surface expected by `stdcompat`.
- `char.mli` exposes `external` declarations, so successful builds depend on matching runtime/compiler support for those primitives.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
