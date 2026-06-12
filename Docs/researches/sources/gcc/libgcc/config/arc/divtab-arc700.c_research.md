# Research: sources/gcc/libgcc/config/arc/divtab-arc700.c

## Purpose
This standalone generator program emits a precomputed division table used by ARC700 integer division support.

## Important APIs/Data Structures
Its only API is `main()`. The generated output is an assembly table labeled `.Ldivtab`, containing reciprocals for divisors `256` down to `2`.

## Control Flow
The program prints an assembly banner, iterates through divisor values, normalizes non-power-of-two divisors upward until they reach the required range, computes a scaled reciprocal with floating-point arithmetic, rounds it upward with `ceil`, prints the result as `.long`, and optionally tracks the maximum approximation error.

## Dependencies
It depends on `<stdio.h>` and `<math.h>`, specifically `ceil`.

## Integration Points
This is a build-time code generator rather than runtime code. Its output is meant to be assembled into ARC division support code elsewhere in libgcc.

## Risks
Because it uses host floating-point math at generation time, reproducibility depends on the host toolchain behaving consistently. It also embeds algorithmic assumptions about ARC700’s reciprocal-table consumer.

## Test/Build Signals
Useful signals are deterministic table output and acceptable approximation error for all generated reciprocals.
