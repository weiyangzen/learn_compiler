# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/gc.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `Gc`. Defines runtime garbage-collector controls, statistics, alarms, and heap-compaction tuning hooks. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 3 type declarations, 7 values, 15 externals, 0 exceptions, and 0 module/module-type declarations.
- Key declared types: `stat`, `control`, and `alarm`.
- Key callable entry points: `print_stat`, `allocated_bytes`, `finalise`, `finalise_last`, `finalise_release`, `create_alarm`, `delete_alarm`, `stat`, `quick_stat`, and `counters`.

## Control Flow
The flow is runtime-control oriented: read counters/heap stats, adjust collector parameters, trigger slices/compactions, and optionally register alarms for periodic callbacks.

## Dependencies
- signature-visible dependencies stay mostly within core builtin/stdlib types. runtime primitives: `caml_gc_stat`, `caml_gc_quick_stat`, `caml_gc_counters`, `caml_gc_get`, `caml_gc_set`, `caml_gc_minor`, `caml_gc_major_slice`, and `caml_gc_major`. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with runtime tuning, profiling, memory diagnostics, and code that must coordinate allocation-sensitive behavior.

## Risks
Tuning the collector or depending on precise statistics can create performance regressions and highly runtime-specific behavior.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Gc` signature for the `4.05` directory.
- Surface metrics for regression spotting: 3 type declarations, 7 values, 15 externals, 0 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: externals present, no deprecation attributes in this snapshot, and no nested functor/module abstractions exposed.
