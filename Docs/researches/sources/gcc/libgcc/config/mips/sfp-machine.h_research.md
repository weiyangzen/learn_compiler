# Research: sources/gcc/libgcc/config/mips/sfp-machine.h

## Purpose
This header configures libgcc's soft-float core for MIPS targets. It binds generic soft-fp algorithms to MIPS word size, endianness, NaN rules, exception handling, and optional hardware FCSR interaction.

## Important APIs/Data Structures
It defines machine-word types, comparison result types, multiply/divide strategy macros, NaN-selection policy, rounding-mode access, and alias helpers. Representative macros include _FP_W_TYPE_SIZE, _FP_W_TYPE, _FP_WS_TYPE, _FP_I_TYPE, TI_BITS, _FP_MUL_MEAT_S, and 39 more.

## Control Flow
There is no runtime control flow in the usual sense. The header steers code generation in the soft-fp templates, with separate compile-time branches for 32-bit versus 64-bit MIPS and for NAN2008 versus older NaN behavior.

## Dependencies
It depends on the generic soft-fp framework to consume these macros correctly, and on MIPS-specific builtins when hard-float exception handling is enabled.

## Integration Points
Any libgcc soft-float implementation built for MIPS includes this header to specialize the generic arithmetic core. That means every soft-float comparison, conversion, or arithmetic helper indirectly depends on the choices here.

## Risks
NaN propagation, exception bits, and rounding modes are observable floating-point semantics, so even small macro mistakes become cross-platform behavior differences. The header also mixes pure software emulation with hardware FCSR plumbing for hard-float builds, increasing the configuration surface.

## Test/Build Signals
Successful assembly or compilation into the MIPS libgcc objects is the first signal. Runtime coverage should exercise the corresponding ABI path, such as startup sequencing, soft-float emulation, unwind through a signal frame, or helper calls emitted by the compiler.
