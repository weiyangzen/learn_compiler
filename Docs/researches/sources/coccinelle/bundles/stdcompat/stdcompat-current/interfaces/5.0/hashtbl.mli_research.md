# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/5.0/hashtbl.mli

## Purpose
Defines mutable hash tables, randomized hashing controls, iteration/folding, and functorized custom-key tables. This `hashtbl` interface is the OCaml `5.0` snapshot carried under `stdcompat-current/interfaces` so downstream code can type-check against a stable signature while tracking upstream standard-library evolution.

## Important APIs/Data Structures
- Key types: `t`, `statistics`, `key`.
- Module and functor surface: `HashedType`, `S`, `SeededHashedType`, `SeededS`, `Make`, `MakeSeeded`.
- Representative values/functions: `create`, `clear`, `reset`, `copy`, `add`, `find`, `find_opt`, `find_all`, `mem`, `remove`, `replace`, `iter`.
- Low-level externals: none exposed at the signature level.
- Exceptions and error signals: none exposed at the signature level.

## Control Flow
The signature suggests a build/query/transform cycle: callers construct values, inspect membership or size, apply traversal/fold operations, and convert to or from lists/sequences when crossing module boundaries.

## Dependencies
- Explicit module references in the signature: `Seq`, `H`.
- Runtime/compiler primitive bindings: none exposed at the signature level.
- Packaging context: the file lives in the versioned stdcompat interface tree for OCaml `5.0`, so any consumer depends on this path matching the corresponding upstream compiler release.

## Integration Points
It integrates with algorithmic code that constructs collections, transforms them, and exposes them to iteration, folding, or sequence conversion APIs. In stdcompat terms, this file is an API contract that other compatibility modules can re-export or adapt without depending directly on one compiler-version-specific standard library.

## Risks
- Because this is an interface-only file, semantic guarantees come from matching the upstream implementation; signature drift or missing declarations would break the compatibility contract during compilation.
- Mutation during iteration and hash/randomization assumptions are typical failure points for callers.
- The main maintenance risk is API parity across compiler versions: even small renames, labeling changes, or added helpers alter how stdcompat must present this module.

## Test/Build Signals
- Signature inventory from this file: `3` type declarations, `4` module types, `2` modules/functors, `29` `val` items, `0` `external` bindings, `0` exceptions.
- Build signal: this reportable surface is useful only if code compiled against OCaml `5.0` can resolve the same names, arities, labels, and abstract/public type boundaries shown here.
- Test signal: downstream compatibility checks should verify representative creation/use/error flows for the exported API categories and ensure no declarations disappear or change labels between supported compiler versions.
