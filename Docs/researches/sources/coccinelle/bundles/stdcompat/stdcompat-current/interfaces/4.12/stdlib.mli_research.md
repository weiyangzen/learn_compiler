# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.12/stdlib.mli

## Purpose
Aggregates the standard runtime-facing environment for the target compiler version, including operators, IO, modules, and base types.

The signature declares 9 type definition(s), 13 exception(s), 56 nested module or module-type item(s), 180 value/external entry point(s), and 91 explicit runtime primitive binding(s). Its breadth matters because it re-exports or centralizes large parts of the standard environment.

## Important APIs/Data Structures
- `raise` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `invalid_arg` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `failwith` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `compare` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `open_in` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `open_out` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `ref` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `LargeFile` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type fpclass`, `type in_channel`, `type out_channel`, `type open_flag`.
- The file exposes 91 `external` binding(s), signaling direct coupling to runtime primitives or C-backed support rather than pure signature-level code alone.

## Control Flow
The file presents the full runtime-facing environment of a compiler snapshot, so downstream control flow enters through whichever operator, module, or IO primitive a caller imports from it.

## Dependencies
- Cross-module references to `CamlinternalFormatBasics`.
- Channel IO types (`in_channel`/`out_channel`)
- Typed format descriptors (`format`, `format4`, or `format6`)
- `bytes` buffers for mutable binary/text payloads
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.12` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.
- Because it aggregates other interfaces, changes here fan out broadly into modules that rely on ambient opens or re-exported namespaces rather than explicit qualification.

## Risks
- This wide compatibility surface mixes pure operators, exceptions, mutation, IO, and runtime hooks.
- Because it defines the ambient environment for a compiler-version snapshot, even small signature shifts have broad compatibility impact.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.12/stdlib.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.12` surface expected by `stdcompat`.
- `stdlib.mli` exposes `external` declarations, so successful builds depend on matching runtime/compiler support for those primitives.
- Exception declarations are part of the observable ABI; tests should cover both normal and failure paths because callers may pattern-match on these constructors directly.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
