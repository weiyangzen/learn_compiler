# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.14/oo.mli

## Purpose
Declares helpers for OCaml object/class metadata, method tables, identity, and runtime support for the object system. This `oo` interface is the OCaml `4.14` snapshot carried under `stdcompat-current/interfaces` so downstream code can type-check against a stable signature while tracking upstream standard-library evolution.

## Important APIs/Data Structures
- Key types: none exposed at the signature level.
- Module and functor surface: none exposed at the signature level.
- Representative values/functions: `copy`, `new_method`, `public_method_label`.
- Low-level externals: `id`.
- Exceptions and error signals: none exposed at the signature level.

## Control Flow
Calls here usually bracket runtime effects: initialize or register state, invoke low-level primitives, then observe runtime-managed outputs such as backtraces, GC stats, serialized values, or domain execution results.

## Dependencies
- Explicit module references in the signature: `CamlinternalOO`.
- Runtime/compiler primitive bindings: `%field1`.
- Packaging context: the file lives in the versioned stdcompat interface tree for OCaml `4.14`, so any consumer depends on this path matching the corresponding upstream compiler release.

## Integration Points
It integrates closely with OCaml runtime services, so callers often combine it with exception handling, GC control, serialization, or foreign/runtime hooks. In stdcompat terms, this file is an API contract that other compatibility modules can re-export or adapt without depending directly on one compiler-version-specific standard library.

## Risks
- Because this is an interface-only file, semantic guarantees come from matching the upstream implementation; signature drift or missing declarations would break the compatibility contract during compilation.
- Object metadata and method-table helpers expose runtime details that are brittle when class layouts or dynamic dispatch expectations change.
- The main maintenance risk is API parity across compiler versions: even small renames, labeling changes, or added helpers alter how stdcompat must present this module.

## Test/Build Signals
- Signature inventory from this file: `0` type declarations, `0` module types, `0` modules/functors, `3` `val` items, `1` `external` bindings, `0` exceptions.
- Build signal: this reportable surface is useful only if code compiled against OCaml `4.14` can resolve the same names, arities, labels, and abstract/public type boundaries shown here.
- Test signal: downstream compatibility checks should verify representative creation/use/error flows for the exported API categories and ensure no declarations disappear or change labels between supported compiler versions.
