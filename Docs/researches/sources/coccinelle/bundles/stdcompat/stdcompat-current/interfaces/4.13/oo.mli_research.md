# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.13/oo.mli

## Purpose
Provides object-system runtime support, method labels, slot metadata, and introspection helpers for OCaml objects.

The signature declares 0 type definition(s), 0 exception(s), 0 nested module or module-type item(s), 4 value/external entry point(s), and 1 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `copy` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `id` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `new_method` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `public_method_label` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- The file exposes 1 `external` binding(s), signaling direct coupling to runtime primitives or C-backed support rather than pure signature-level code alone.

## Control Flow
The module coordinates method labels, instance variables, and runtime object metadata used by compiled object-oriented code paths.

## Dependencies
- Cross-module references to `CamlinternalOO`.
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.13` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.

## Risks
- Object metadata and method tables are runtime-sensitive and easy to misuse outside compiler-generated paths.
- Dynamic dispatch helpers can hide failures until runtime.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.13/oo.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.13` surface expected by `stdcompat`.
- `oo.mli` exposes `external` declarations, so successful builds depend on matching runtime/compiler support for those primitives.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
