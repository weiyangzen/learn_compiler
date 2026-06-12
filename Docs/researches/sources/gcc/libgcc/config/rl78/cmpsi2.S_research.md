# Research: sources/gcc/libgcc/config/rl78/cmpsi2.S

## Purpose
This file implements signed and unsigned 32-bit comparison helpers, plus a bytewise buffer compare helper, for RL78.

## Important APIs/Data Structures
- Exported helpers:
  - `___cmpsi2`
  - `___ucmpsi2`
  - `__gcc_bcmp`
- Return convention for compare helpers: `0` for less-than, `1` for equal, `2` for greater-than.

## Control Flow
- `___cmpsi2` initializes the result to equal, compares high words first, and if they differ converts the unsigned carry result into a signed one by XORing with operand sign bits.
- If high words match, it compares low words and returns equal or less/greater accordingly.
- `___ucmpsi2` shares the signed routine’s tail labels for less/greater and low-word comparison but skips the signed carry fixup.
- `__gcc_bcmp` walks two byte buffers until size is exhausted or a mismatch is found, then returns the signed byte difference.

## Dependencies
- Depends on `vregs.h` and RL78 flag semantics.

## Integration Points
- Used for lowered 32-bit relational operators and for a compact `bcmp`-style helper in libgcc.

## Risks
- Shared internal labels between signed and unsigned compare paths are efficient but fragile.
- The less/equal/greater return encoding is libgcc-specific, not a normal boolean.

## Test/Build Signals
- Signed boundary cases around sign-bit transitions and mixed-sign compares are the critical tests.
- `__gcc_bcmp` needs equality, prefix-match, and first-difference validation.
