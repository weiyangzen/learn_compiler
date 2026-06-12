# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.12/uchar.mli

## Purpose
Defines scalar Unicode code points with validity checks, numeric conversion, and comparison helpers.

The signature declares 1 type definition(s), 0 exception(s), 0 nested module or module-type item(s), 17 value/external entry point(s), and 0 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `min` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `max` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `bom` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `rep` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `succ` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `pred` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `is_valid` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `of_int` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type t`.

## Control Flow
Operations are pure comparisons, validity checks, and conversions around scalar Unicode code points.

## Dependencies
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.12` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.

## Risks
- The type represents scalar values, not encoded byte sequences, so callers must still handle UTF encodings elsewhere.
- Invalid scalar creation paths must be rejected consistently.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.12/uchar.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.12` surface expected by `stdcompat`.
- The file is a pure signature surface with no inline implementation clues, so confidence must come from downstream type-checking and behavioral tests of modules that implement or wrap it.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
