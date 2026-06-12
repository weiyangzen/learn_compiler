# Research: sources/gcc/gcc/config/i386/avxmath.h

## Purpose
Overrides generic x86 defaults so an AVX-oriented configuration uses SSE floating-point math by default and treats AVX as part of the default subtarget ISA set.

## Important APIs/Data Structures
- `TARGET_FPMATH_DEFAULT`
- `TARGET_SUBTARGET_ISA_DEFAULT`
- Option mask constants such as `OPTION_MASK_ISA_AVX`, `OPTION_MASK_ISA_SSE4_2`

## Control Flow
There are no functions. The header simply undefines prior target defaults and replaces them with AVX-biased macros. Inclusion order matters because these definitions are meant to override earlier generic target settings.

## Dependencies
Depends on the surrounding i386 target configuration headers for `FPMATH_SSE` and the various `OPTION_MASK_ISA_*` constants.

## Integration Points
This file plugs into GCC target configuration assembly, not user code. It influences default code-generation assumptions for math and ISA selection before explicit command-line overrides are applied.

## Risks
Because it changes defaults rather than adding isolated APIs, accidental inclusion in the wrong target configuration would silently change generated code. It also assumes the listed ISA mask set is coherent for the intended subtarget family.

## Test/Build Signals
Signals are indirect: target configuration builds should show AVX in default ISA masks, and compiler option tests should confirm SSE math is the default without explicit `-mfpmath` changes.
