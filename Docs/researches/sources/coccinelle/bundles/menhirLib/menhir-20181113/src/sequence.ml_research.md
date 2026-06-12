# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/sequence.ml

## Purpose
This module implements a lightweight persistent sequence type optimized for constant-time concatenation and linear-time materialization to lists.

## Important APIs/Data Structures
- `type 'a seq = SZero | SOne of 'a | SConcat of 'a seq * 'a seq`
- Exposed operations are `empty`, `singleton`, `append`, `elements`, `concat`, and `first`.
- A key invariant is that the left child of `SConcat` is never empty.

## Control Flow
- `append` enforces the left-nonempty invariant by returning `ys` directly when the left side is `SZero`.
- `elements` recursively traverses the concatenation tree and accumulates into a list.
- `concat` folds `append` over a list of sequences.
- `first` walks down the left spine and relies on the nonempty-left invariant to avoid extra checks.

## Dependencies
- No nonstandard dependencies; pure recursive code only.

## Integration Points
- Useful for building ordered collections incrementally without repeatedly copying lists.
- Particularly suitable for compiler pipelines where concatenation frequency is high and flattening is deferred.

## Risks
- `first` asserts false on empty sequences, so callers must maintain nonemptiness.
- Tree shape can become unbalanced; while concatenation is constant-time, traversal cost depends on accumulated structure.

## Test/Build Signals
- The module is intentionally minimal and documents its core invariant directly in comments.
- Pure structure plus small API makes it easy to reason about and test indirectly via list conversion.
