# Research: sources/gcc/gcc/testsuite/gcc.target/i386/spill_to_mask-2.c

## Purpose
This wrapper reuses `spill_to_mask-1.c` to exercise the same mask-spill regression with `DTYPE16` selected.

## Important APIs/Data Structures
The file contains no original logic beyond `#include "spill_to_mask-1.c"`. All functions, macros, and dataflow come from the included body, but `DTYPE` resolves to `u16` here.

## Control Flow
The preprocessor first defines `DTYPE16` through the command line, then includes the shared SHA-like kernel source. GCC compiles that kernel for 16-bit data and the testsuite scans assembly to ensure the forbidden mask boolean instructions do not appear.

## Dependencies
It depends on `spill_to_mask-1.c` and the same AVX-512 backend spill behavior.

## Integration Points
This is one member of a type-matrix built on the shared source body, used to show the regression is not limited to 32-bit operands.

## Risks
The type aliases in the shared file are unusual for some modes, so maintenance requires reading the include body carefully. Any change to the shared source affects all wrappers.

## Test/Build Signals
Success is compile-only with no `knot`, `kxor`, `kor`, or `kandn` in the emitted assembly.
