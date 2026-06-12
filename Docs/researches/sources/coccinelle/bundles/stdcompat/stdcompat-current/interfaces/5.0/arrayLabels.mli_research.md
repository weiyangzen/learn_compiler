# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/5.0/arrayLabels.mli

## Purpose
Provides the labeled-argument variant of the Array API so callers can use named parameters while keeping array semantics. This `arrayLabels` interface is the OCaml `5.0` snapshot carried under `stdcompat-current/interfaces` so downstream code can type-check against a stable signature while tracking upstream standard-library evolution.

## Important APIs/Data Structures
- Key types: `t`.
- Module and functor surface: `Floatarray`.
- Representative values/functions: `init`, `make_matrix`, `append`, `concat`, `sub`, `copy`, `fill`, `blit`, `to_list`, `of_list`, `iter`, `iteri`.
- Low-level externals: `length`, `get`, `set`, `make`, `create_float`, `unsafe_get`, `unsafe_set`, `create`.
- Exceptions and error signals: none exposed at the signature level.

## Control Flow
The signature suggests a build/query/transform cycle: callers construct values, inspect membership or size, apply traversal/fold operations, and convert to or from lists/sequences when crossing module boundaries.

## Dependencies
- Explicit module references in the signature: `Seq`.
- Runtime/compiler primitive bindings: `%array_length`, `%array_safe_get`, `%array_safe_set`, `caml_make_vect`, `caml_make_float_vect`, `%array_unsafe_get`, `%array_unsafe_set`, `caml_floatarray_create`, `%floatarray_length`, `%floatarray_safe_get`, `%floatarray_safe_set`, `%floatarray_unsafe_get`.
- Packaging context: the file lives in the versioned stdcompat interface tree for OCaml `5.0`, so any consumer depends on this path matching the corresponding upstream compiler release.

## Integration Points
It integrates with algorithmic code that constructs collections, transforms them, and exposes them to iteration, folding, or sequence conversion APIs. In stdcompat terms, this file is an API contract that other compatibility modules can re-export or adapt without depending directly on one compiler-version-specific standard library.

## Risks
- Because this is an interface-only file, semantic guarantees come from matching the upstream implementation; signature drift or missing declarations would break the compatibility contract during compilation.
- The main maintenance risk is API parity across compiler versions: even small renames, labeling changes, or added helpers alter how stdcompat must present this module.

## Test/Build Signals
- Signature inventory from this file: `1` type declarations, `0` module types, `1` modules/functors, `35` `val` items, `8` `external` bindings, `0` exceptions.
- Build signal: this reportable surface is useful only if code compiled against OCaml `5.0` can resolve the same names, arities, labels, and abstract/public type boundaries shown here.
- Test signal: downstream compatibility checks should verify representative creation/use/error flows for the exported API categories and ensure no declarations disappear or change labels between supported compiler versions.
