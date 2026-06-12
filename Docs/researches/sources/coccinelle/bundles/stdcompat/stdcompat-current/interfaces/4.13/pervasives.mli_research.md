# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.13/pervasives.mli

## Purpose
Aggregates the classic pre-opened standard environment: exceptions, operators, conversions, channels, references, and basic types.

The signature declares 9 type definition(s), 1 exception(s), 1 nested module or module-type item(s), 178 value/external entry point(s), and 90 explicit runtime primitive binding(s). Its breadth matters because it re-exports or centralizes large parts of the standard environment.

## Important APIs/Data Structures
- `raise` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `invalid_arg` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `failwith` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `compare` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `open_in` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `open_out` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `ref` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `(!)` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type nonrec fpclass`, `type nonrec in_channel`, `type nonrec out_channel`, `type nonrec open_flag`.
- The file exposes 90 `external` binding(s), signaling direct coupling to runtime primitives or C-backed support rather than pure signature-level code alone.

## Control Flow
This is the ambient environment: arithmetic, comparisons, exceptions, IO, references, and conversions are all called directly by downstream code without extra module qualification.

## Dependencies
- Cross-module references to `CamlinternalFormatBasics`.
- Cross-module references to `Stdlib`.
- Channel IO types (`in_channel`/`out_channel`)
- Typed format descriptors (`format`, `format4`, or `format6`)
- `bytes` buffers for mutable binary/text payloads
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.13` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.
- Because it aggregates other interfaces, changes here fan out broadly into modules that rely on ambient opens or re-exported namespaces rather than explicit qualification.

## Risks
- This large surface includes partial functions, exceptions, mutable references, and IO side effects.
- Because it is pre-opened by convention, changes ripple widely and are hard to audit locally.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.13/pervasives.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.13` surface expected by `stdcompat`.
- `pervasives.mli` exposes `external` declarations, so successful builds depend on matching runtime/compiler support for those primitives.
- Exception declarations are part of the observable ABI; tests should cover both normal and failure paths because callers may pattern-match on these constructors directly.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
