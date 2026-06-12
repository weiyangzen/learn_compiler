# Research: sources/gcc/gcc/testsuite/gcc.target/i386/spill_to_mask-3.c

## Purpose
This compile-only wrapper reruns the shared mask-spill stress test with `DTYPE8` selected to cover narrow-element behavior.

## Important APIs/Data Structures
All executable content is inherited from `spill_to_mask-1.c`. The only local role is selecting `DTYPE8` via the command line before inclusion.

## Control Flow
The included kernel is compiled for the 8-bit configuration, then assembly is scanned to ensure the same forbidden mask instructions are absent.

## Dependencies
It depends on the included base file and AVX-512 x86 backend allocation behavior.

## Integration Points
This extends the `spill_to_mask` regression matrix across another operand width without duplicating the core stress workload.

## Risks
Because the file is only a wrapper, its intent is easy to miss in isolation. The same assembly brittleness as the base test applies here.

## Test/Build Signals
Success is compile-only with no `knot`, `kxor`, `kor`, or `kandn` in assembly.
