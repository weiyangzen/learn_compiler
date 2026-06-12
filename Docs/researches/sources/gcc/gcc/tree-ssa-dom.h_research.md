# Research: sources/gcc/gcc/tree-ssa-dom.h

## Purpose
This header exposes a single DOM utility predicate used outside the main implementation file: recognition of simple induction-variable increment statements. It is the public surface for a narrowly scoped analysis helper from `tree-ssa-dom.cc`.

## Important APIs and data structures
- `simple_iv_increment_p (gimple *)`: returns true when a statement is a simple SSA induction-variable increment of the form "copy chain from a PHI-fed value, then plus/minus/pointer-plus update back into the PHI cycle".
- No new data structures are introduced here; callers operate on existing GCC `gimple *` statements.

## Control flow
The header contains no executable logic. Callers include it and invoke `simple_iv_increment_p` when they need to know whether a candidate assignment is part of a trivial IV update that should be treated specially.

## Dependencies
- Requires the `gimple` type declaration from GCC IR headers.
- Guarded by `GCC_TREE_SSA_DOM_H`.
- Coupled directly to the implementation in `tree-ssa-dom.cc`.

## Integration points
- In `tree-ssa-dom.cc`, the predicate is used by redundancy-elimination logic to avoid rewriting canonical IV increments in ways that would interfere with later loop reasoning.
- Other passes can include this header to reuse the same notion of "simple IV increment" instead of open-coding pattern matches.
- Keeping the helper in the header but the algorithm in the `.cc` file minimizes exported surface while still sharing a useful loop-analysis primitive.

## Risks
- The predicate is intentionally syntactic and follows copy chains until a PHI, so callers must not mistake it for a full scalar-evolution proof.
- If other passes rely on stronger semantics than the implementation provides, they may incorrectly preserve or transform statements.
- Because the helper follows only trivial copy chains, future IR shapes could require updates to avoid false negatives.

## Test/build signals
- The immediate build signal is whether callers compiling against this header still resolve `simple_iv_increment_p`.
- Runtime confidence comes from DOM and loop-optimization regressions: this helper mainly matters when preserving IV structure across transformations.
