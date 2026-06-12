# Research: sources/gcc/libgcc/config/m68k/fpgnulib.c

## Purpose
This file is a stripped-down software floating-point implementation for m68k targets, covering libgcc entry points that are not supplied by `lb1sf68.S`. It also offers an optional `EXTFLOAT` mode that emulates extended-precision entry points by converting through `double`.

## Important APIs/Data Structures
- Important scalar-layout helpers are the IEEE field macros (`SIGNBIT`, `EXP`, `MANT`, `EXPD`, `MANTD`, `EXPX`, and related constants) and the unions `float_long`, `double_long`, and `long_double_long`.
- The non-`EXTFLOAT` section implements routines such as `__unordsf2`, `__unorddf2`, `__floatunsidf`, `__floatsidf`, `__floatunsisf`, `__floatsisf`, `__extendsfdf2`, `__truncdfsf2`, `__fixdfsi`, `__fixsfsi`, and `__cmpdf2`.
- The `EXTFLOAT` section adds extended-format entry points including `__unordxf2`, `__extenddfxf2`, `__truncxfdf2`, `__extendsfxf2`, `__truncxfsf2`, `__floatsixf`, `__floatunsixf`, `__fixxfsi`, arithmetic wrappers like `__addxf3`, and comparison wrappers like `__cmpxf2`.

## Control Flow
- The basic float/double routines unpack IEEE fields from integer representations, normalize denormals when needed, and repack results after conversion or comparison logic.
- Integer-to-float conversions left-shift until the hidden bit lands in position, then build the exponent and mantissa explicitly in the destination format.
- Float/double truncation and extension routines convert between layouts by adjusting exponent bias and moving mantissa fragments between the packed unions.
- The `EXTFLOAT` half deliberately takes a shortcut: many extended-precision math and compare entry points just cast through `double`, sacrificing full precision for code size and simplicity.

## Dependencies
- The file is self-contained in source terms but depends on m68k object layout assumptions such as how `double` and `long double` map onto the declared unions.
- The optional `EXTFLOAT` build requires recompiling the file with `-DEXTFLOAT` and, for the current implementation, excludes `__mcoldfire__`.

## Integration Points
- These routines fill gaps in the m68k libgcc soft-float surface when equivalent assembly helpers are absent from `lb1sf68.S`.
- The file integrates with GCC's standard soft-float lowering by exporting the canonical libgcc helper names the compiler expects.

## Risks
- The file's own comments admit reduced accuracy, especially in the extended-precision wrappers and some multiply/rounding paths, so it should be treated as compatibility code rather than numerically strong software FP.
- The manual union-based layout assumptions are sensitive to endianness, ABI, and `long double` format changes.
- The split between functions implemented here and functions implemented in assembly means symbol-selection regressions can be configuration-specific and hard to spot without broad target testing.

## Test/Build Signals
- There are no file-local tests; validation comes from m68k soft-float regression suites covering conversions, comparisons, NaNs, denormals, and extended-format compatibility.
- Build signal includes successful compilation both with and without `-DEXTFLOAT`, depending on which libgcc variant is being produced.
