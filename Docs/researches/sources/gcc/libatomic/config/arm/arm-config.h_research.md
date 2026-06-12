# Research: sources/gcc/libatomic/config/arm/arm-config.h

## Purpose
Translates compiler-provided ARM feature macros into simpler libatomic capability flags describing exclusive-store support and available barrier instructions.

## Important APIs/Data Structures
- `HAVE_STREX` is defined when `__ARM_FEATURE_LDREX` reports word-sized exclusive operations.
- `HAVE_STREXBHD` is defined when byte, halfword, doubleword, and word exclusive operations are all available.
- `HAVE_DMB` and `HAVE_DMB_MCR` distinguish native DMB support on ARMv7+ versus the ARMv6 MCR-based barrier sequence.

## Control Flow
All logic is preprocessor-only. The file branches on `__ARM_FEATURE_LDREX` and `__ARM_ARCH`, then emits capability macros consumed by later ARM-specific source files.

## Dependencies
- Compiler predefined macros `__ARM_FEATURE_LDREX` and `__ARM_ARCH`.
- Downstream ARM libatomic sources that test these macros to choose implementations.

## Integration Points
`config/arm/exch_n.c` uses these flags to decide whether to emit custom subword `ldrex/strex` exchange loops. Linux ARM host configuration also uses them to decide when kernel helper fallbacks are required for compare-exchange or barriers.

## Risks
This file is only as correct as the compiler’s target macros. A mismatch between the actual runtime CPU and the compile-time architecture level can cause libatomic to assume instructions exist when they do not, which is why some Linux ARM paths still use ifuncs and kernel helpers.

## Test/Build Signals
Preprocessor inspection or target-specific build logs should show the expected capability macros for ARMv6, ARMv7, and later profiles. Functional validation comes indirectly from ARM atomic tests selecting the right code paths for subword CAS, load/store barriers, and 64-bit helper usage.
