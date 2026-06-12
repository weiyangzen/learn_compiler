# Research: sources/gcc/gcc/testsuite/gcc.target/i386/spill_to_mask-4.c

## Purpose
This x86-64-only wrapper applies the shared mask-spill regression to the `DTYPE64` configuration.

## Important APIs/Data Structures
Like the other wrappers, it contributes no new runtime logic; all functions and macros come from `spill_to_mask-1.c`. The target restriction excludes ia32, and `DTYPE64` is set via compiler options.

## Control Flow
The compiler preprocesses the shared kernel under the 64-bit configuration and then the testsuite checks that no forbidden mask boolean instructions appear in the assembly output.

## Dependencies
It depends on `spill_to_mask-1.c`, x86-64 availability, and AVX-512 backend spill handling.

## Integration Points
This completes the type-width matrix for the `spill_to_mask` family and demonstrates the same allocator property on non-ia32 targets.

## Risks
As an include wrapper, it inherits all shared-source maintenance risks. The assembly scan remains specific to one implementation approach.

## Test/Build Signals
Success is compile-only on non-ia32 targets with no `knot`, `kxor`, `kor`, or `kandn` matches.
