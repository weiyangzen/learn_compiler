# Research: sources/gcc/libgcc/config/rs6000/float128-p10.c

## Purpose
Provides POWER10/ISA 3.1 hardware wrappers for IEEE-128 and 128-bit integer conversion operations that are not available on earlier hardware.

## Important APIs/data structures
- Exports `__floattikf_hw`, `__floatuntikf_hw`, `__fixkfti_hw`, and `__fixunskfti_hw`.
- Requires both `__FLOAT128_HARDWARE__` and `_ARCH_PWR10`.

## Control flow
- Each helper is a direct cast between `TFtype` and `TItype_ppc`/`UTItype_ppc`.

## Dependencies
- Includes `soft-fp.h` and `quad-float128.h`.

## Integration points
- Serves as the ISA 3.1-specific hardware endpoint selected by the ifunc layer for 128-bit integer conversions.

## Risks
- Must never be built for pre-POWER10 codegen; the file enforces this with compile-time errors.

## Test/build signals
- Validation should confirm these symbols only resolve on POWER10-capable environments and match software conversion semantics.

