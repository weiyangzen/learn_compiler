# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.07/gc.mli
## Purpose
Garbage-collector control and telemetry signature for querying runtime statistics, mutating GC parameters, and installing finalization/alarm hooks.

## Important APIs/Data Structures
notable functions: `stat`, `counters`, `get`, `set`, `minor`, `major_slice`, `major`, `full_major`, `compact`, `print_stat`, `allocated_bytes`, `finalise` named types: `stat`, `control`, `alarm`

## Control Flow
Callers alternate between observation (`stat`, `counters`, `quick_stat`) and side-effecting control operations (`set`, `minor`, `major`, `compact`, finalizers, alarms). Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends on `out_channel`, runtime primitive `gc_stat`, runtime primitive `gc_counters`, runtime primitive `gc_get`, runtime primitive `gc_set`, runtime primitive `gc_minor`, runtime primitive `gc_major_slice`, runtime primitive `gc_major`, runtime primitive `gc_full_major`.

## Integration Points
This file sits under the versioned `interfaces/3.07` snapshot tree, so its direct role is to preserve the public surface of `gc` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
These APIs directly affect runtime behavior, so incorrect assumptions about field layout or the presence of newer hooks such as `finalise_release` can cause subtle compatibility bugs. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. This is the earliest listed snapshot for the module in this work item, so later versions are the main drift reference. Later `3.08` drift: added values: `quick_stat`, `finalise_release`; runtime primitive rebinding: `stat` `gc_stat` -> `caml_gc_stat`, `counters` `gc_counters` -> `caml_gc_counters`, `get` `gc_get` -> `caml_gc_get`, `set` `gc_set` -> `caml_gc_set`, `minor` `gc_minor` -> `caml_gc_minor`.
