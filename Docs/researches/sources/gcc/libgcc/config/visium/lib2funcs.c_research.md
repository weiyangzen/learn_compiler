# Research: sources/gcc/libgcc/config/visium/lib2funcs.c

## Purpose
This file is the shared Visium implementation body for 64-bit division/modulo helpers and trampoline parity tagging. Multiple tiny wrapper sources include it with different `L_*` selectors to produce separate libgcc symbols.

## Important APIs/Data Structures
The main exported routines are `__udivmoddi4`, `__divdi3`, `__moddi3`, `__umoddi3`, `__udivdi3`, and `__set_trampoline_parity`. Important supporting pieces are the `DWunion`/word typedefs from `libgcc2.h`, the `umul_ppmm`, `sub_ddmmss`, and `udiv_qqrnnd` macros, and the internal `parity_bit` helper used by trampoline processing.

## Control Flow
The file first computes the usable libgcc word size from `MIN_UNITS_PER_WORD` and `LIBGCC2_UNITS_PER_WORD`, then includes `libgcc2.h` and defines Visium-specific arithmetic primitives. `__udivmoddi4` is the core algorithm: it splits numerator and denominator into high/low words, handles the one-word-divisor fast path, rejects divide-by-zero by intentionally evaluating `1 / d0`, and otherwise normalizes the divisor, estimates the quotient with `udiv_qqrnnd`, corrects overestimates, and optionally stores the remainder.

The signed wrappers convert operands to unsigned magnitude, call `__udivmoddi4`, and reapply signs to quotient or remainder as needed. `__set_trampoline_parity` iterates over the trampoline words and ORs in a parity bit computed by repeated XOR folding in `parity_bit`.

## Dependencies
It depends on GCC target headers (`tconfig.h`, `tsystem.h`, `coretypes.h`, `tm.h`, `libgcc_tm.h`) and `libgcc2.h` for type definitions and helper macros. It also depends on Visium arithmetic instructions via inline assembly, especially `sub.l`, `subc.l`, `writemd`, `divdu`, `readmda`, `readmdb`, and `readmdc`.

## Integration Points
This source is not usually compiled directly; wrapper files such as `divdi3.c`, `udivdi3.c`, `moddi3.c`, and `set_trampoline_parity.c` include it with one selector macro each. That makes it the central implementation node for several libgcc runtime symbols on Visium.

## Risks
The divide core is correctness-sensitive and has multiple paths for normalization, quotient adjustment, and remainder reconstruction. It also relies on libgcc's machine-mode assumptions and on intentional divide-by-zero behavior to trap bad inputs, so small type or macro changes can have outsized effects.

## Test/Build Signals
The file advertises its own build gating through `L_*` macros and `LIBGCC2_UNITS_PER_WORD` checks. Practical validation comes from arithmetic regression tests for signed/unsigned 64-bit division and from any trampoline-generation tests that exercise `__set_trampoline_parity`.
