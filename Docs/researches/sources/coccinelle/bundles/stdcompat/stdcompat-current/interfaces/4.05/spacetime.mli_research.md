# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/spacetime.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `Spacetime`. Defines runtime allocation/profiling interfaces for the Spacetime instrumentation subsystem. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 1 type declarations, 5 values, 0 externals, 0 exceptions, and 2 module/module-type declarations.
- Key declared types: `t`.
- Key callable entry points: `enabled`, `create`, `save_event`, `save_and_close`, and `save_event_for_automatic_snapshots`.
- Higher-level abstraction hooks: `Series` and `Snapshot`.

## Control Flow
Profiling flow is runtime-mediated: callers enable or query instrumentation state and consume allocation/profiling snapshots emitted by the instrumented runtime.

## Dependencies
- signature-visible module references: `Series`. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with profiling-enabled runtime builds and tooling that consumes allocation traces or snapshots.

## Risks
Availability is runtime-build dependent, so callers must tolerate profiling-specific behavior or absent instrumentation outside supported builds.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Spacetime` signature for the `4.05` directory.
- Surface metrics for regression spotting: 1 type declarations, 5 values, 0 externals, 0 exceptions, and 2 module/module-type declarations.
- Explicit compatibility cues in the file: no runtime externals exposed, no deprecation attributes in this snapshot, and functor/module abstractions present.
