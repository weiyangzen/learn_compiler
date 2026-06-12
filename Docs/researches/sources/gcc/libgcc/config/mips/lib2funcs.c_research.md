# Research: sources/gcc/libgcc/config/mips/lib2funcs.c

## Purpose
This file enables a narrow slice of generic `libgcc2.c` arithmetic helpers for the MIPS R5900 64-bit environment. It exists because that target needs software replacements for instructions the ISA variant does not provide correctly.

## Important APIs/Data Structures
Rather than defining routines directly, it sets feature macros such as LIBGCC2_UNITS_PER_WORD, L_muldi3, L_divdi3, L_moddi3, L_udivdi3, L_umoddi3, and 1 more and then includes "libgcc2.c". The selected helpers cover `__muldi3`, signed and unsigned 64-bit division, modulo, and combined divide/mod support.

## Control Flow
There is effectively no local control flow. The file configures the compilation environment and delegates implementation generation to `libgcc2.c`.

## Dependencies
It depends on the `__mips64` and `_MIPS_ARCH_R5900` preprocessor conditions and on the generic libgcc arithmetic implementation in `libgcc2.c`.

## Integration Points
The produced object participates in the MIPS libgcc archive only for the targeted R5900 configuration, supplying helpers the backend can call when hardware `DMULT` or `DDIV` is unavailable.

## Risks
Because the behavior is macro-driven, accidental changes to the selected symbols or word-size settings would silently generate the wrong helper set. The file also inherits any semantic assumptions baked into `libgcc2.c` for multiword arithmetic.

## Test/Build Signals
Successful assembly or compilation into the MIPS libgcc objects is the first signal. Runtime coverage should exercise the corresponding ABI path, such as startup sequencing, soft-float emulation, unwind through a signal frame, or helper calls emitted by the compiler.
