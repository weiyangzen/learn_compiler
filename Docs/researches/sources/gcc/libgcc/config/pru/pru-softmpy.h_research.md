# Research: sources/gcc/libgcc/config/pru/pru-softmpy.h

## Purpose
This header is a tiny shared template for software multiply helpers on PRU, used when hardware multiply or specialized assembly is unavailable or undesirable.

## Important APIs/Data Structures
- Generated function `C2(__pruabi_softmpy,NAME_MODE)(UINT_TYPE a, UINT_TYPE b)`.
- Required template parameters: `UINT_TYPE`, `NAME_MODE`, and token-pasting macros `C2`/`C2B`.

## Control Flow
- Implements multiplication by repeated shift-add:
  - initialize accumulator `rv` to zero,
  - iterate while `b` is nonzero and bit count is within operand width,
  - add `a` into `rv` when low bit of `b` is set,
  - left-shift `a`, right-shift `b`.

## Dependencies
- Depends on the including file to set operand type and naming.

## Integration Points
- Included by `softmpyi.c` and `softmpyll.c` to emit 32-bit and 64-bit PRU ABI multiply helpers.

## Risks
- Pure software algorithm is simple but slower than hardware/assembly helpers.
- The loop bound uses `sizeof(UINT_TYPE) * 8`; wrong typedef width would change semantics.

## Test/Build Signals
- Straightforward multiplication correctness tests across zero, one, overflow-wrap, and sparse-bit multipliers are the key signals.
