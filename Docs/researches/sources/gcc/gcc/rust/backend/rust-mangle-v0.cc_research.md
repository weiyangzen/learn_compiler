# Research: sources/gcc/gcc/rust/backend/rust-mangle-v0.cc

## Purpose
This file implements the newer Rust v0 mangling scheme for the GCC Rust backend. It translates Rust item paths, HIR identities, type forms, and generic substitutions into `_R...` symbols following the v0 mangling RFC structure, although the implementation is still partial.

## Important APIs/data structures
- `struct V0Path`: mutable path-assembly record with fields for prefix, namespace, nested path, identifier, disambiguator, impl metadata, and generic affixes. `as_string()` serializes one of the supported grammar forms (`N`, `M`, `X`, `C`).
- Type prefix helpers:
  - `v0_tuple_prefix`
  - `v0_numeric_prefix`
  - `v0_simple_type_prefix`
  - `v0_complex_type_prefix`
  - `v0_type_prefix`
- Integer/disambiguation helpers:
  - `v0_integer_62`
  - `v0_opt_integer_62`
  - `v0_disambiguator`
- Identifier/generic helpers:
  - `v0_identifier` performs punycode-based Unicode encoding and length-prefixing.
  - `v0_generic_args` serializes function substitution arguments.
- Path constructors:
  - `v0_type_path`, `v0_function_path`, `v0_scope_path`, `v0_crate_path`, `v0_inherent_or_trait_impl_path`, `v0_closure`
- Main exported API:
  - `v0_mangle_item(Context*, const TyTy::BaseType*, const Resolver::CanonicalPath&)`

## Control flow
The mangling process is path-driven:
1. `v0_mangle_item` starts the symbol with `_R` and delegates body construction to `v0_path`.
2. `v0_path` iterates each canonical-path segment and resolves the segment’s node to a HIR id through `Analysis::Mappings`.
3. For each segment, it branches by lookup kind:
  - impl item: function vs constant
  - trait item: function vs const, though trait function support currently reaches `rust_unreachable()`
  - ordinary item: function/module/trait/static/constant/type/impl distinctions
  - closure expression: encodes a closure namespace with the HIR id as disambiguator
  - fallback: treated as a crate root
4. These branches incrementally rewrite the current `V0Path`.
5. Type/generic substructures are emitted through helper functions:
  - simple scalar kinds map to single-letter codes;
  - ADTs recurse back into `v0_path`;
  - generic function paths add `I ... E` around serialized substitution arguments.

## Dependencies
- `rust-mangle.h` for the exported declaration.
- GCC Rust frontend structures:
  - `Context`
  - `TyTy::*`
  - `Resolver::CanonicalPath`
  - `Analysis::Mappings`
  - `HIR::{Item, ImplItem, TraitItem, Expr, ImplBlock, Function, TraitItemFunc}`
- Support libraries:
  - `optional.h`
  - `rust-base62.h`
  - `rust-unicode.h`
  - `rust-punycode.h`
  - `rust-compile-type.h`
  - `rust-diagnostics.h`, `rust-system.h`

## Integration points
- Selected by `Mangler::mangle_item` when global mangling mode is `V0`.
- Depends heavily on the resolver-to-HIR mapping tables to recover semantic category information for each canonical-path segment.
- Pulls substitution arguments from `TyTy::FnType`, so monomorphized generic functions get distinct symbols.
- Uses crate numbers, HIR ids, and type encodings as symbol disambiguators, tying ABI stability to those upstream numbering schemes.

## Risks
- The implementation is explicitly incomplete:
  - tuple mangling only handles unit;
  - complex types mention missing support for refs, slices, `dyn`, and wider generic handling;
  - impl path currently hardcodes `"C5crate"` as a dummy value;
  - some item-kind classifications are annotated `FIXME: correct?`;
  - trait-function path handling currently calls `rust_unreachable()`.
- Several unsupported states terminate with `rust_unreachable` or `rust_internal_error_at`, so malformed or simply unimplemented path kinds can hard-stop compilation.
- Generic information in canonical paths is not fully handled, noted by the `FIXME` about paths like `crate::S<i32>`.
- Stability against rustc is uncertain until the TODO/FIXME gaps are closed, especially around impls and complex type forms.

## Test/build signals
- `rust_debug("Start mangling...")` and final debug output provide trace points when backend debug logging is enabled.
- Assertions guard UTF-8 decoding, punycode encoding, and type/path invariants.
- Strong test targets include:
  - crate/module/function/type item paths
  - inherent vs trait impl methods
  - closures
  - Unicode identifiers
  - generic functions with substitutions
  - expected rejection paths for unsupported item and type categories.
