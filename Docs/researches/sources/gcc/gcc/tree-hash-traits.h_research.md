# Research: sources/gcc/gcc/tree-hash-traits.h

## Purpose
This header defines a hash/equality trait for trees based on structural operand equivalence rather than pointer identity. It is intended for GCC hash tables that need expression canonicalization semantics consistent with `operand_equal_p`.

## Important APIs/Data Structures
- `tree_operand_hash : ggc_ptr_hash<tree_node>`
- Trait methods:
  - `hash(const value_type &)` delegates to `iterative_hash_expr`
  - `equal(const value_type &, const compare_type &)` delegates to `operand_equal_p(..., 0)`

## Control Flow
- A GCC garbage-collected hash table instantiates this trait.
- During insert/lookup, the table calls `hash` to compute an expression hash and `equal` to confirm structural equivalence.
- Equality is explicitly based on operands and expression shape, not tree address identity.

## Dependencies
- Requires GCC tree hashing/equality helpers:
  - `iterative_hash_expr`
  - `operand_equal_p`
- Inherits from `ggc_ptr_hash<tree_node>`, tying it to GCC’s GC-aware hash-table infrastructure.

## Integration Points
- Suitable for common-subexpression-like caches or canonicalization tables that need to treat separate but equivalent tree nodes as the same key.
- Complements pointer-based tree maps elsewhere in GCC by providing a structural alternative.

## Risks
- The trait assumes `iterative_hash_expr` and `operand_equal_p` stay semantically aligned; if one changes without the other, collision or lookup behavior becomes inconsistent.
- The third argument to `operand_equal_p` is hard-coded to `0`, so callers get the default comparison mode only.
- Structural hashing can be more expensive than pointer hashing and may be sensitive to expression forms that are equivalent only after folding.

## Test/Build Signals
- Build signal: any user of `hash_table<tree_operand_hash>` relies on the declarations and inline definitions here matching GCC hash-table expectations.
- Runtime signal: expression hash tables using this trait should merge structurally equal trees even when they are distinct nodes.
