# Research: sources/gcc/libgcc/config/gcn/lib2-divmod-di.c

## Purpose
Implements the 64-bit scalar divide/modulo fallback for the amdgcn libgcc port, exporting helper symbols GCC calls when integer division is not expanded inline.

## Important APIs/Data Structures
- Packed quotient/remainder unions let one core division pass feed multiple public libgcc entry points.
- The unsigned helper uses a restoring-division shift/subtract loop.
- The signed helper normalizes signs, delegates to the unsigned helper, and restores quotient/remainder sign semantics.

## Control Flow
The unsigned path left-shifts the denominator and tracking bit until alignment with the numerator, then walks the bit back down while subtracting where possible. The signed wrapper converts operands to magnitudes, calls the unsigned helper, and fixes quotient/remainder signs before public wrappers unpack the requested half.

## Dependencies
Depends on `lib2-gcn.h` for mode-based scalar typedefs and on the libgcc helper naming convention expected by GCC lowering.

## Integration Points
This file is part of the scalar arithmetic runtime used by compiler-generated calls on amdgcn and is the scalar reference for the vector divide helpers in the same directory.

## Risks
There is no explicit divide-by-zero path, and the signed edge case for the most-negative value relies on standard libgcc two's-complement assumptions.

## Test/Build Signals
Build signal is successful amdgcn libgcc compilation with the expected symbols. Runtime signal is parity with scalar division/modulo expectations across mixed-sign cases.
