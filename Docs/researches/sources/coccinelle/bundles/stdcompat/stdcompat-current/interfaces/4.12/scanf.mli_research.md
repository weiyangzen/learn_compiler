# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.12/scanf.mli

## Purpose
Declares typed scanf-style parsers, scan buffers, format validation helpers, and failure-reporting entry points.

The signature declares 1 type definition(s), 1 exception(s), 1 nested module or module-type item(s), 11 value/external entry point(s), and 0 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `bscanf` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `sscanf` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `scanf` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `kscanf` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `format_from_string` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `unescaped` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `Scanning` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `Scan_failure` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type ('a, 'b, 'c, 'd) scanner`.

## Control Flow
The scanning engine consumes characters from scan buffers according to typed format descriptors, dispatching parsed values into callback continuations or raising failures.

## Dependencies
- Cross-module references to `Scanning`.
- Cross-module references to `Stdlib`.
- Channel IO types (`in_channel`/`out_channel`)
- Typed format descriptors (`format`, `format4`, or `format6`)
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.12` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.
- The typed format/scanning signatures integrate directly with channels, buffers, strings, and the compiler-checked `format*` descriptors that downstream modules embed in their own APIs.

## Risks
- Mismatches between format strings and inputs fail at runtime and often surface as exceptions.
- Scanning consumes input incrementally, so partial reads can leave buffers in surprising states.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.12/scanf.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.12` surface expected by `stdcompat`.
- Exception declarations are part of the observable ABI; tests should cover both normal and failure paths because callers may pattern-match on these constructors directly.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
