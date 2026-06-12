# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.14/printexc.mli

## Purpose
Defines exception-to-string conversion, raw backtrace capture, and uncaught-exception reporting hooks. This `printexc` interface is the OCaml `4.14` snapshot carried under `stdcompat-current/interfaces` so downstream code can type-check against a stable signature while tracking upstream standard-library evolution.

## Important APIs/Data Structures
- Key types: `t`, `raw_backtrace`, `raw_backtrace_entry`, `backtrace_slot`, `location`, `raw_backtrace_slot`.
- Module and functor surface: `Slot`.
- Representative values/functions: `to_string`, `to_string_default`, `print`, `catch`, `print_backtrace`, `get_backtrace`, `record_backtrace`, `backtrace_status`, `register_printer`, `use_printers`, `raw_backtrace_entries`, `get_raw_backtrace`.
- Low-level externals: `raise_with_backtrace`, `get_callstack`.
- Exceptions and error signals: none exposed at the signature level.

## Control Flow
Calls here usually bracket runtime effects: initialize or register state, invoke low-level primitives, then observe runtime-managed outputs such as backtraces, GC stats, serialized values, or domain execution results.

## Dependencies
- Explicit module references in the signature: none exposed at the signature level.
- Runtime/compiler primitive bindings: `%raise_with_backtrace`, `caml_get_current_callstack`.
- Packaging context: the file lives in the versioned stdcompat interface tree for OCaml `4.14`, so any consumer depends on this path matching the corresponding upstream compiler release.

## Integration Points
It integrates closely with OCaml runtime services, so callers often combine it with exception handling, GC control, serialization, or foreign/runtime hooks. In stdcompat terms, this file is an API contract that other compatibility modules can re-export or adapt without depending directly on one compiler-version-specific standard library.

## Risks
- Because this is an interface-only file, semantic guarantees come from matching the upstream implementation; signature drift or missing declarations would break the compatibility contract during compilation.
- Backtrace capture depends on runtime settings and can leak sensitive detail if surfaced directly in production logs.
- The main maintenance risk is API parity across compiler versions: even small renames, labeling changes, or added helpers alter how stdcompat must present this module.

## Test/Build Signals
- Signature inventory from this file: `6` type declarations, `0` module types, `1` modules/functors, `29` `val` items, `2` `external` bindings, `0` exceptions.
- Build signal: this reportable surface is useful only if code compiled against OCaml `4.14` can resolve the same names, arities, labels, and abstract/public type boundaries shown here.
- Test signal: downstream compatibility checks should verify representative creation/use/error flows for the exported API categories and ensure no declarations disappear or change labels between supported compiler versions.
