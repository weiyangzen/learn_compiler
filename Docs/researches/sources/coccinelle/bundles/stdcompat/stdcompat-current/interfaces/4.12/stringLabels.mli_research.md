# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.12/stringLabels.mli

## Purpose
Re-exports the immutable string API with labels for substring, search, and blit-style arguments.

The signature declares 1 type definition(s), 0 exception(s), 0 nested module or module-type item(s), 46 value/external entry point(s), and 8 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `make` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `init` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `length` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `get` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `concat` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `equal` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `compare` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `contains_from` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type t`.
- The file exposes 8 `external` binding(s), signaling direct coupling to runtime primitives or C-backed support rather than pure signature-level code alone.

## Control Flow
The module preserves `String` control flow while making substring and blit argument roles explicit via labels.

## Dependencies
- Cross-module references to `Seq`.
- `bytes` buffers for mutable binary/text payloads
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.12` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.
- Sequence conversion functions provide a bridge to lazy pipelines, allowing callers to move between container APIs and `Seq.t`-based processing.

## Risks
- Labels help readability, but substring bounds and byte-oriented semantics remain the same as `String`.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.12/stringLabels.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.12` surface expected by `stdcompat`.
- `stringLabels.mli` exposes `external` declarations, so successful builds depend on matching runtime/compiler support for those primitives.
- Sequence conversion functions are a useful regression signal: they exercise traversal order and allocation boundaries without requiring knowledge of hidden representations.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
