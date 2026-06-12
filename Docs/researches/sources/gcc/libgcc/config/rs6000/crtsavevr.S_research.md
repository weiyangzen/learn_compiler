# Research: sources/gcc/libgcc/config/rs6000/crtsavevr.S

## Purpose
Provides chained save helpers for callee-saved Altivec vector registers `v20`-`v31`.

## Important APIs/data structures
- Exports hidden `_savevr_20` through `_savevr_31`.
- Includes `ppc-asm.h` with `__ALTIVEC__` forced on.

## Control flow
- Each entry stores one vector register at a fixed stack offset and falls through to save the remaining registers.

## Dependencies
- Requires Altivec assembly support and the ABI-defined vector save area.

## Integration points
- Used by PowerPC prolog helpers when the compiler chooses out-of-line vector save sequences.

## Risks
- Instruction offsets are part of the helper ABI because callers may branch into the middle of the chain.

## Test/build signals
- Validate with functions saving different vector-register ranges and by inspecting generated helper calls.

