# Research: sources/coccinelle/main.mli

## Purpose
This interface file is intentionally empty, indicating the main executable module does not publish a programmatic API.

## Important APIs/Data Structures
- No values or types are exported.

## Control Flow
There is no control flow in the interface. The empty signature reinforces that `main.ml` is an application entrypoint, not a library surface.

## Dependencies
None in the interface itself.

## Integration Points
The absence of exports means consumers should use `Enter` for embedding rather than importing the top-level executable module.

## Risks
An empty interface can still matter in builds by explicitly constraining the module to export nothing. That avoids accidental API leakage from the implementation.

## Test/Build Signals
The build signal is simply that the implementation and empty interface remain consistent.
