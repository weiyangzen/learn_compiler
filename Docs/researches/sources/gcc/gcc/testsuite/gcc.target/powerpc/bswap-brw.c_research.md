# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bswap-brw.c

## Purpose
This file checks PowerPC instruction selection for the `__builtin_bswap*` family under different widths and ISA levels.

## Important APIs/Data Structures
- Defined entry points: `bswap_int`, `bswap_int_dbl`.
- Key builtins/intrinsics: `__builtin_bswap32`.
- Data layout notes: Altivec/VSX vector lane types are central to the test.

## Control Flow
This file serves mainly as a shared helper or include and has no standalone runtime path of interest.

## Dependencies
Target gating is expressed through `/* { dg-require-effective-target power10_ok } */`. Compilation settings come from `/* { dg-options "-O2 -mdejagnu-cpu=power10" } */`.

## Integration Points
Backend integration is asserted through explicit assembler scans such as `{\mbrw\M`, `{\mxxbrw\M} {xfail {has_arch_pwr10 && {! has_arch_ppc64`.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern.

## Test/Build Signals
- Primary mode: helper/include source.
- Options: `/* { dg-options "-O2 -mdejagnu-cpu=power10" } */`
- Target gates: `/* { dg-require-effective-target power10_ok } */`
- Assembler expectations: `{\mbrw\M`, `{\mxxbrw\M} {xfail {has_arch_pwr10 && {! has_arch_ppc64`
