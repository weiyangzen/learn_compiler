# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.13/obj.mli

## Purpose
Exposes low-level runtime representation accessors for tags, fields, blocks, and unsafe value coercions.

The signature declares 2 type definition(s), 0 exception(s), 3 nested module or module-type item(s), 42 value/external entry point(s), and 17 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `Closure` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `Extension_constructor` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `Ephemeron` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `repr` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `obj` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `magic` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `is_block` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `is_int` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type t`, `type raw_data`.
- The file exposes 17 `external` binding(s), signaling direct coupling to runtime primitives or C-backed support rather than pure signature-level code alone.

## Control Flow
Most operations inspect or mutate runtime blocks directly by tag and field index, bypassing ordinary type-directed control flow.

## Dependencies
- Cross-module references to `Int32`.
- `bytes` buffers for mutable binary/text payloads
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.13` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.

## Risks
- The entire module is unsafe: callers can violate type abstraction and runtime invariants.
- Code using runtime tags and representation details is tightly coupled to compiler/runtime internals.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.13/obj.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.13` surface expected by `stdcompat`.
- `obj.mli` exposes `external` declarations, so successful builds depend on matching runtime/compiler support for those primitives.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
