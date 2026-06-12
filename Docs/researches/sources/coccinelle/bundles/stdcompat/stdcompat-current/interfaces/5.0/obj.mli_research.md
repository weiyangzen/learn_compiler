# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/5.0/obj.mli

## Purpose
Exposes low-level runtime representation primitives for arbitrary values; this is the unsafe escape hatch around the typed language. This `obj` interface is the OCaml `5.0` snapshot carried under `stdcompat-current/interfaces` so downstream code can type-check against a stable signature while tracking upstream standard-library evolution.

## Important APIs/Data Structures
- Key types: `t`, `raw_data`, `obj_t`.
- Module and functor surface: `Closure`, `Extension_constructor`, `Ephemeron`.
- Representative values/functions: `is_block`, `double_field`, `set_double_field`, `first_non_constant_constructor_tag`, `last_non_constant_constructor_tag`, `forcing_tag`, `cont_tag`, `lazy_tag`, `closure_tag`, `object_tag`, `infix_tag`, `forward_tag`.
- Low-level externals: `repr`, `obj`, `magic`, `is_int`, `tag`, `size`, `reachable_words`, `field`.
- Exceptions and error signals: none exposed at the signature level.

## Control Flow
Control flow is usually representation-centric: extract raw runtime structure, reinterpret or mutate it, then hand the value back to typed code with the assumption that invariants were preserved manually.

## Dependencies
- Explicit module references in the signature: `Int32`.
- Runtime/compiler primitive bindings: `%identity`, `%obj_is_int`, `caml_obj_tag`, `%obj_size`, `caml_obj_reachable_words`, `%obj_field`, `%obj_set_field`, `caml_obj_compare_and_swap`, `caml_obj_is_shared`, `caml_obj_raw_field`, `caml_obj_set_raw_field`, `caml_obj_block`.
- Packaging context: the file lives in the versioned stdcompat interface tree for OCaml `5.0`, so any consumer depends on this path matching the corresponding upstream compiler release.

## Integration Points
It integrates only where higher-level typed abstractions are insufficient and runtime representation access is required. In stdcompat terms, this file is an API contract that other compatibility modules can re-export or adapt without depending directly on one compiler-version-specific standard library.

## Risks
- Because this is an interface-only file, semantic guarantees come from matching the upstream implementation; signature drift or missing declarations would break the compatibility contract during compilation.
- This interface is intentionally unsafe: representation assumptions can violate type soundness, crash at runtime, or break across compiler releases.
- The exposed surface includes stateful or low-level behavior that is hard to validate by type checking alone; runtime tests need to cover exceptional paths and resource/liveness concerns.

## Test/Build Signals
- Signature inventory from this file: `3` type declarations, `0` module types, `3` modules/functors, `39` `val` items, `17` `external` bindings, `0` exceptions.
- Build signal: this reportable surface is useful only if code compiled against OCaml `5.0` can resolve the same names, arities, labels, and abstract/public type boundaries shown here.
- Test signal: downstream compatibility checks should verify representative creation/use/error flows for the exported API categories and ensure no declarations disappear or change labels between supported compiler versions.
