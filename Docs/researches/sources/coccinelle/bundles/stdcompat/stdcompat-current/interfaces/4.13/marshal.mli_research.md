# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.13/marshal.mli

## Purpose
Declares binary serialization and deserialization entry points for values crossing process, file, or runtime boundaries.

The signature declares 1 type definition(s), 0 exception(s), 0 nested module or module-type item(s), 10 value/external entry point(s), and 2 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `to_channel` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `to_bytes` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `to_string` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `to_buffer` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `from_channel` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `from_bytes` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `from_string` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `header_size` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type extern_flags`.
- The file exposes 2 `external` binding(s), signaling direct coupling to runtime primitives or C-backed support rather than pure signature-level code alone.

## Control Flow
Serialization functions walk object graphs and emit bytes to strings, buffers, or channels; deserialization reconstructs values by consuming those bytes back through the runtime.

## Dependencies
- Channel IO types (`in_channel`/`out_channel`)
- `bytes` buffers for mutable binary/text payloads
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.13` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.

## Risks
- Binary marshaling is unsafe across incompatible runtime expectations and should not be treated as a secure interchange format.
- Deserialization can recreate arbitrary values and should be constrained to trusted inputs.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.13/marshal.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.13` surface expected by `stdcompat`.
- `marshal.mli` exposes `external` declarations, so successful builds depend on matching runtime/compiler support for those primitives.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
