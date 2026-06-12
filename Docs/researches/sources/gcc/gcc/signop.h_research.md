# Research: sources/gcc/gcc/signop.h

## Purpose
This header defines a tiny enum used across GCC to express whether an operation should be interpreted with signed or unsigned semantics.

## Important APIs/data structures
- `enum signop { SIGNED, UNSIGNED };`

## Control flow
- None directly; this is a pure type definition used by other APIs to switch behavior.

## Dependencies
- No internal includes or complex type requirements.
- The comment points callers to `TYPE_SIGN` on tree types as the usual way to derive the appropriate `signop`.

## Integration points
- Used by arithmetic, comparison, folding, and range-related helpers that need explicit signedness instead of re-deriving it repeatedly.
- Acts as a simple bridge between tree type information and low-level operation-selection code.

## Risks
- The enum is intentionally minimal; code that needs richer distinctions such as signless modes or mixed-type behavior must not overfit it.
- Miscomputing `TYPE_SIGN` upstream will propagate incorrect semantics into all consumers using this enum.

## Test/build signals
- No dedicated tests or implementation file.
- Its stability and size suggest it is foundational shared vocabulary relied on widely in the compiler middle end.
