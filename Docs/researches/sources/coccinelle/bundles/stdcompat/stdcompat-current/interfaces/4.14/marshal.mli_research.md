# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.14/marshal.mli

## Purpose
Declares binary serialization and deserialization primitives for OCaml values, including flags that trade portability, sharing, and safety. This `marshal` interface is the OCaml `4.14` snapshot carried under `stdcompat-current/interfaces` so downstream code can type-check against a stable signature while tracking upstream standard-library evolution.

## Important APIs/Data Structures
- Key types: `extern_flags`.
- Module and functor surface: none exposed at the signature level.
- Representative values/functions: `to_channel`, `to_buffer`, `from_channel`, `from_bytes`, `from_string`, `header_size`, `data_size`, `total_size`.
- Low-level externals: `to_bytes`, `to_string`.
- Exceptions and error signals: none exposed at the signature level.

## Control Flow
Calls here usually bracket runtime effects: initialize or register state, invoke low-level primitives, then observe runtime-managed outputs such as backtraces, GC stats, serialized values, or domain execution results.

## Dependencies
- Explicit module references in the signature: none exposed at the signature level.
- Runtime/compiler primitive bindings: `caml_output_value_to_bytes`, `caml_output_value_to_string`.
- Packaging context: the file lives in the versioned stdcompat interface tree for OCaml `4.14`, so any consumer depends on this path matching the corresponding upstream compiler release.

## Integration Points
It integrates closely with OCaml runtime services, so callers often combine it with exception handling, GC control, serialization, or foreign/runtime hooks. In stdcompat terms, this file is an API contract that other compatibility modules can re-export or adapt without depending directly on one compiler-version-specific standard library.

## Risks
- Because this is an interface-only file, semantic guarantees come from matching the upstream implementation; signature drift or missing declarations would break the compatibility contract during compilation.
- Serialized values depend on runtime compatibility and can be unsafe for untrusted data; opaque sharing/custom blocks may not round-trip as expected.
- The exposed surface includes stateful or low-level behavior that is hard to validate by type checking alone; runtime tests need to cover exceptional paths and resource/liveness concerns.

## Test/Build Signals
- Signature inventory from this file: `1` type declarations, `0` module types, `0` modules/functors, `8` `val` items, `2` `external` bindings, `0` exceptions.
- Build signal: this reportable surface is useful only if code compiled against OCaml `4.14` can resolve the same names, arities, labels, and abstract/public type boundaries shown here.
- Test signal: downstream compatibility checks should verify representative creation/use/error flows for the exported API categories and ensure no declarations disappear or change labels between supported compiler versions.
