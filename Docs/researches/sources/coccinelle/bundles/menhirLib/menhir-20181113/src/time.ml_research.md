# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/time.ml

## Purpose
This module provides lightweight timing utilities for Menhir's internal phases, gated by `Settings.timings`.

## Important APIs/Data Structures
- `tick : string -> unit` reports elapsed user CPU time since the previous tick.
- `type chrono = float ref`, plus `fresh`, `chrono`, and `display`, support independent accumulators for finer-grained profiling.
- `clock : Unix.process_times ref` stores the last global timing checkpoint.

## Control Flow
- `tick` checks `Settings.timings`, reads `Unix.times()` twice around the checkpoint boundary, prints the delta to `stderr`, and resets `clock`.
- `chrono` wraps an arbitrary thunk, measuring only when timings are enabled and accumulating the elapsed user CPU time into the provided `float ref`.
- `display` prints an accumulated chrono value only when timing output is active.

## Dependencies
- Opens `Unix` and `Printf`.
- Reads the global `Settings.timings` flag.

## Integration Points
- Backend and analysis modules can cheaply instrument coarse phases with `tick` and nested tasks with dedicated `chrono` refs.
- Output goes directly to `stderr`, aligning with build-log style diagnostics.

## Risks
- The module measures user CPU time (`tms_utime`), not wall-clock latency, so I/O-heavy or subprocess-heavy phases may look cheaper than they feel.
- Because timing output is driven by top-level globals and side effects, ordering of calls affects interpretation.

## Test/Build Signals
- The API is intentionally small and conditional, suggesting its main regression surface is "no output unless enabled" and sane formatted timing lines when enabled.
- `tableBackend.ml` explicitly calls `Time.tick`, confirming integration into major code-generation phases.
