# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bswap-brh.c

## Purpose
This file checks PowerPC instruction selection for the `__builtin_bswap*` family under different widths and ISA levels.

## Important APIs/Data Structures
- Defined entry points: `bswap_short`.
- Key builtins/intrinsics: `__builtin_bswap16`.
- Data layout notes: State is minimal and mostly carried through local scalars and wrapper parameters.

## Control Flow
This file serves mainly as a shared helper or include and has no standalone runtime path of interest.

## Dependencies
Target gating is expressed through `/* { dg-require-effective-target power10_ok } */`. Compilation settings come from `/* { dg-options "-O2 -mdejagnu-cpu=power10" } */`.

## Integration Points
Backend integration is asserted through explicit assembler scans such as `{\mbrh\M`.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern.

## Test/Build Signals
- Primary mode: helper/include source.
- Options: `/* { dg-options "-O2 -mdejagnu-cpu=power10" } */`
- Target gates: `/* { dg-require-effective-target power10_ok } */`
- Assembler expectations: `{\mbrh\M`
