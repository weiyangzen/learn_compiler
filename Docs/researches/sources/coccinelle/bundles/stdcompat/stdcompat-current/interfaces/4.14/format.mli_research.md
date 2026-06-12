# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.14/format.mli

## Purpose
Exposes the pretty-printing engine, formatter state, typed formatters, boxes, tags, and output backends.

The signature declares 10 type definition(s), 0 exception(s), 0 nested module or module-type item(s), 153 value/external entry point(s), and 0 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `pp_open_box` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `pp_print_string` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `pp_print_break` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `pp_print_flush` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `fprintf` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `asprintf` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `kfprintf` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `open_box` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type formatter`, `type geometry`, `type stag`, `type tag`.

## Control Flow
The formatter maintains mutable pretty-printing state. Callers open boxes/tags, emit tokens and breaks, and eventually flush through configurable output functions.

## Dependencies
- Cross-module references to `Buffer`.
- Cross-module references to `Either`.
- Cross-module references to `Seq`.
- Channel IO types (`in_channel`/`out_channel`)
- Typed format descriptors (`format`, `format4`, or `format6`)
- `bytes` buffers for mutable binary/text payloads

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.14` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.
- The typed format/scanning signatures integrate directly with channels, buffers, strings, and the compiler-checked `format*` descriptors that downstream modules embed in their own APIs.

## Risks
- Pretty-printing correctness depends on disciplined box/tag balancing and formatter state management.
- Typed formats are safe at compile time, but complex continuation-based printers are easy to misuse.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.14/format.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.14` surface expected by `stdcompat`.
- The file is a pure signature surface with no inline implementation clues, so confidence must come from downstream type-checking and behavioral tests of modules that implement or wrap it.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
