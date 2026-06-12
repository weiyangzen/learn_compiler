# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.14/stringLabels.mli

## Purpose
Provides labeled-argument variants of the String API for substring, search, and blit-oriented operations. This `stringLabels` interface is the OCaml `4.14` snapshot carried under `stdcompat-current/interfaces` so downstream code can type-check against a stable signature while tracking upstream standard-library evolution.

## Important APIs/Data Structures
- Key types: `t`.
- Module and functor surface: none exposed at the signature level.
- Representative values/functions: `make`, `init`, `empty`, `of_bytes`, `to_bytes`, `concat`, `cat`, `equal`, `compare`, `starts_with`, `ends_with`, `contains_from`.
- Low-level externals: `length`, `get`, `create`, `set`, `unsafe_get`, `unsafe_set`, `unsafe_blit`, `unsafe_fill`.
- Exceptions and error signals: none exposed at the signature level.

## Control Flow
The signature suggests a build/query/transform cycle: callers construct values, inspect membership or size, apply traversal/fold operations, and convert to or from lists/sequences when crossing module boundaries.

## Dependencies
- Explicit module references in the signature: `Seq`, `Uchar`.
- Runtime/compiler primitive bindings: `%string_length`, `%string_safe_get`, `caml_create_string`, `%string_safe_set`, `%string_unsafe_get`, `%string_unsafe_set`, `caml_blit_string`, `caml_fill_string`.
- Packaging context: the file lives in the versioned stdcompat interface tree for OCaml `4.14`, so any consumer depends on this path matching the corresponding upstream compiler release.

## Integration Points
It integrates with algorithmic code that constructs collections, transforms them, and exposes them to iteration, folding, or sequence conversion APIs. In stdcompat terms, this file is an API contract that other compatibility modules can re-export or adapt without depending directly on one compiler-version-specific standard library.

## Risks
- Because this is an interface-only file, semantic guarantees come from matching the upstream implementation; signature drift or missing declarations would break the compatibility contract during compilation.
- The main maintenance risk is API parity across compiler versions: even small renames, labeling changes, or added helpers alter how stdcompat must present this module.

## Test/Build Signals
- Signature inventory from this file: `1` type declarations, `0` module types, `0` modules/functors, `68` `val` items, `8` `external` bindings, `0` exceptions.
- Build signal: this reportable surface is useful only if code compiled against OCaml `4.14` can resolve the same names, arities, labels, and abstract/public type boundaries shown here.
- Test signal: downstream compatibility checks should verify representative creation/use/error flows for the exported API categories and ensure no declarations disappear or change labels between supported compiler versions.
