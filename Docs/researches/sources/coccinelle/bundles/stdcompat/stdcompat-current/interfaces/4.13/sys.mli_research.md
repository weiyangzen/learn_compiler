# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.13/sys.mli

## Purpose
Provides runtime environment, OS interaction, signal handling, and process-level configuration queries.

The signature declares 2 type definition(s), 1 exception(s), 1 nested module or module-type item(s), 64 value/external entry point(s), and 17 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `Immediate64` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `Break` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `argv` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `executable_name` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `file_exists` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `is_directory` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `remove` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `rename` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type backend_type`, `type signal_behavior`.
- The file exposes 17 `external` binding(s), signaling direct coupling to runtime primitives or C-backed support rather than pure signature-level code alone.

## Control Flow
Calls query or mutate process-global runtime state, often by delegating to the host OS for environment, filesystem, timing, or signal information.

## Dependencies
- Cross-module references to `Immediate`.
- Cross-module references to `Non_immediate`.
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.13` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.

## Risks
- Environment and signal APIs are platform-dependent and often process-global.
- Query functions can return different answers across operating systems, shells, and containerized builds.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.13/sys.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.13` surface expected by `stdcompat`.
- `sys.mli` exposes `external` declarations, so successful builds depend on matching runtime/compiler support for those primitives.
- Exception declarations are part of the observable ABI; tests should cover both normal and failure paths because callers may pattern-match on these constructors directly.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
