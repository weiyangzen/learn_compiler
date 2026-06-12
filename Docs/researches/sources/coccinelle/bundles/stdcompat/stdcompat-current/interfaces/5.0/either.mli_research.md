# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/5.0/either.mli

## Purpose
Provides a sum type for values that may be one of two alternatives, plus helpers for constructing and consuming that distinction. This `either` interface is the OCaml `5.0` snapshot carried under `stdcompat-current/interfaces` so downstream code can type-check against a stable signature while tracking upstream standard-library evolution.

## Important APIs/Data Structures
- Key types: `t`.
- Module and functor surface: none exposed at the signature level.
- Representative values/functions: `left`, `right`, `is_left`, `is_right`, `find_left`, `find_right`, `map_left`, `map_right`, `map`, `fold`, `iter`, `for_all`.
- Low-level externals: none exposed at the signature level.
- Exceptions and error signals: none exposed at the signature level.

## Control Flow
Typical flow is branch-sensitive: construct an optional/result/either value, map or fold over the present branch, and decide explicitly how absence or error cases propagate.

## Dependencies
- Explicit module references in the signature: none exposed at the signature level.
- Runtime/compiler primitive bindings: none exposed at the signature level.
- Packaging context: the file lives in the versioned stdcompat interface tree for OCaml `5.0`, so any consumer depends on this path matching the corresponding upstream compiler release.

## Integration Points
It integrates wherever callers need explicit success/failure or alternative-branch values instead of exceptions or ad-hoc sentinel values. In stdcompat terms, this file is an API contract that other compatibility modules can re-export or adapt without depending directly on one compiler-version-specific standard library.

## Risks
- Because this is an interface-only file, semantic guarantees come from matching the upstream implementation; signature drift or missing declarations would break the compatibility contract during compilation.
- The main maintenance risk is API parity across compiler versions: even small renames, labeling changes, or added helpers alter how stdcompat must present this module.

## Test/Build Signals
- Signature inventory from this file: `1` type declarations, `0` module types, `0` modules/functors, `14` `val` items, `0` `external` bindings, `0` exceptions.
- Build signal: this reportable surface is useful only if code compiled against OCaml `5.0` can resolve the same names, arities, labels, and abstract/public type boundaries shown here.
- Test signal: downstream compatibility checks should verify representative creation/use/error flows for the exported API categories and ensure no declarations disappear or change labels between supported compiler versions.
