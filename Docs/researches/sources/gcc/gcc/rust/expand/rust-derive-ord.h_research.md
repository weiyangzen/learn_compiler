# Research: sources/gcc/gcc/rust/expand/rust-derive-ord.h

## Purpose
Declares the shared derive engine for `Ord` and `PartialOrd`, exposing the mode switch and the helper API used to build lexicographic comparisons.

## Important APIs/Data Structures
- `enum class Ordering { Total, Partial }`: mode selector.
- `fn(Ordering)` and `trait(Ordering)`: simple name mappers used by the implementation.
- `recursive_match`, `make_equal`, `make_cmp_arms`, `cmp_call`: comparison-building helpers.
- `cmp_impl` and `cmp_fn`: trait-impl and function emitters.
- Static temporary names `not_equal`, `self_discr`, `other_discr`.

## Control Flow
The header describes a reusable algorithm: compare submembers one by one, recurse while the result is equal, and otherwise return the first non-equal ordering. Item-kind visitors decide how to gather submembers and when to fall back to discriminant comparison.

## Dependencies
- `rust-ast.h`, `rust-derive-cmp-common.h`, and `rust-derive.h`.
- Uses AST concepts for blocks, expressions, associated items, and match arms.

## Integration Points
- Called from `rust-derive.cc` for both `Ord` and `PartialOrd`.
- Shares comparison support types with `rust-derive-cmp-common.*`.

## Risks
- The header exposes stringly-typed temporary identifiers and no explicit hygiene abstraction.
- Because one class serves two traits, mode-specific corner cases can be introduced by future edits that assume only one return type or trait path.

## Test/Build Signals
No tests are defined here. Useful signals are whether both derive modes produce the expected return type shape and whether union derives are rejected in the implementation.
