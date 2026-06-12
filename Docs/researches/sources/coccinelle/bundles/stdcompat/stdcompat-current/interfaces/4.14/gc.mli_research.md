# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.14/gc.mli

## Purpose
Surfaces garbage-collector statistics, control knobs, finalisation hooks, alarms, and memory profiling entry points.

The signature declares 3 type definition(s), 0 exception(s), 1 nested module or module-type item(s), 24 value/external entry point(s), and 17 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `stat` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `quick_stat` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `get` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `set` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `major` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `finalise` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `create_alarm` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `Memprof` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type stat`, `type control`, `type alarm`.
- The file exposes 17 `external` binding(s), signaling direct coupling to runtime primitives or C-backed support rather than pure signature-level code alone.

## Control Flow
Most calls either query runtime counters or mutate process-global collector settings. Finalisers, alarms, and Memprof trackers introduce callback-driven control paths triggered by runtime events.

## Dependencies
- Cross-module references to `Printexc`.
- Channel IO types (`in_channel`/`out_channel`)
- `bytes` buffers for mutable binary/text payloads
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.14` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.

## Risks
- Tuning GC controls affects latency and memory globally for the process.
- Finalisers, alarms, and Memprof callbacks run asynchronously relative to ordinary business logic.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.14/gc.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.14` surface expected by `stdcompat`.
- `gc.mli` exposes `external` declarations, so successful builds depend on matching runtime/compiler support for those primitives.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
