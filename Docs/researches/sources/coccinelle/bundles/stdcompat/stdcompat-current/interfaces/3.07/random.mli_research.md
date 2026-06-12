# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.07/random.mli
## Purpose
Pseudo-random generator snapshot exposing global-state helpers and the nested `State` module for explicit RNG state.

## Important APIs/Data Structures
notable functions: `init`, `full_init`, `self_init`, `bits`, `int`, `int32`, `nativeint`, `int64`, `float`, `bool`, `get_state`, `set_state`

## Control Flow
Flow starts with seeding (`init`, `full_init`, `self_init`), then repeated sampling across numeric domains through either global functions or `State`-scoped equivalents. Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends mainly on the OCaml core type system and any implementation module that realizes the declared surface.

## Integration Points
This file sits under the versioned `interfaces/3.07` snapshot tree, so its direct role is to preserve the public surface of `random` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
Determinism depends on seed management, and consumers must distinguish global mutable state from explicit RNG state objects. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. This is the earliest listed snapshot for the module in this work item, so later versions are the main drift reference. No later drift is visible inside the listed version slice for this module.
