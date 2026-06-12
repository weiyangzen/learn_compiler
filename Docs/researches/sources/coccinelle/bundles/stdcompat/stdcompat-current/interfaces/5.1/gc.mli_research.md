# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/5.1/gc.mli

## Purpose
Declares garbage-collector statistics, tuning controls, finalization hooks, alarms, and memory-profiling entry points. This `gc` interface is the OCaml `5.1` snapshot carried under `stdcompat-current/interfaces` so downstream code can type-check against a stable signature while tracking upstream standard-library evolution.

## Important APIs/Data Structures
- Key types: `stat`, `control`, `alarm`, `allocation_source`, `allocation`, `tracker`.
- Module and functor surface: `Memprof`.
- Representative values/functions: `print_stat`, `allocated_bytes`, `finalise`, `finalise_last`, `finalise_release`, `create_alarm`, `delete_alarm`, `eventlog_pause`, `eventlog_resume`, `null_tracker`, `start`, `stop`.
- Low-level externals: `stat`, `quick_stat`, `counters`, `minor_words`, `get`, `set`, `minor`, `major_slice`.
- Exceptions and error signals: none exposed at the signature level.

## Control Flow
Calls here usually bracket runtime effects: initialize or register state, invoke low-level primitives, then observe runtime-managed outputs such as backtraces, GC stats, serialized values, or domain execution results.

## Dependencies
- Explicit module references in the signature: `Printexc`.
- Runtime/compiler primitive bindings: `caml_gc_stat`, `caml_gc_quick_stat`, `caml_gc_counters`, `caml_gc_minor_words`, `caml_gc_minor_words_unboxed`, `caml_gc_get`, `caml_gc_set`, `caml_gc_minor`, `caml_gc_major_slice`, `caml_gc_major`, `caml_gc_full_major`, `caml_gc_compaction`.
- Packaging context: the file lives in the versioned stdcompat interface tree for OCaml `5.1`, so any consumer depends on this path matching the corresponding upstream compiler release.

## Integration Points
It integrates closely with OCaml runtime services, so callers often combine it with exception handling, GC control, serialization, or foreign/runtime hooks. In stdcompat terms, this file is an API contract that other compatibility modules can re-export or adapt without depending directly on one compiler-version-specific standard library.

## Risks
- Because this is an interface-only file, semantic guarantees come from matching the upstream implementation; signature drift or missing declarations would break the compatibility contract during compilation.
- GC tuning and finalization hooks are runtime-sensitive; code can become timing-dependent or regress across OCaml versions and workloads.
- The exposed surface includes stateful or low-level behavior that is hard to validate by type checking alone; runtime tests need to cover exceptional paths and resource/liveness concerns.

## Test/Build Signals
- Signature inventory from this file: `6` type declarations, `0` module types, `1` modules/functors, `12` `val` items, `12` `external` bindings, `0` exceptions.
- Build signal: this reportable surface is useful only if code compiled against OCaml `5.1` can resolve the same names, arities, labels, and abstract/public type boundaries shown here.
- Test signal: downstream compatibility checks should verify representative creation/use/error flows for the exported API categories and ensure no declarations disappear or change labels between supported compiler versions.
