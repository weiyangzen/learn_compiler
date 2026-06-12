# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/gMap.ml

## Purpose
Defines the abstract signature Menhir expects from generic map implementations, including domain operations bridged through a corresponding set module.

## Important APIs/Data Structures
- `module type S` with abstract `key` and `'a t`.
- Core map operations: lookup/find, add variants, remove, union, iter/fold, filter, map, compare.
- Special additions: `strict_add` with `Unchanged`, `fine_add`, `fine_union`, `iter2`, `endo_map`.
- Domain integration: nested `module Domain : GSet.S`, plus `domain`, `lift`, `corestrict`.

## Control Flow
This file is purely an interface specification. It encodes expected semantics in comments, especially ordering guarantees and domain equality preconditions for `iter2`.

## Dependencies
Depends on `GSet.S` for the `Domain` submodule contract.

## Integration Points
Concrete implementations such as Patricia-based maps can satisfy this signature, allowing grammar modules to abstract over the specific persistent-map backend.

## Risks
Several semantic requirements are contractual rather than type-enforced, such as “keys are presented in increasing order” and “iter2 requires equal domains”.

## Test/Build Signals
Build-time signal is implementation conformance to this signature. Behavioral confidence depends on concrete map tests elsewhere.
