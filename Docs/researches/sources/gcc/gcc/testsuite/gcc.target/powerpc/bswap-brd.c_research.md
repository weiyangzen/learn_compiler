# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bswap-brd.c

## Purpose
This file checks PowerPC instruction selection for the `__builtin_bswap*` family under different widths and ISA levels.

## Important APIs/Data Structures
- Defined entry points: `bswap_ll`, `bswap_ll_dbl`.
- Key builtins/intrinsics: `__builtin_bswap64`.
- Data layout notes: Altivec/VSX vector lane types are central to the test.

## Control Flow
The control flow is intentionally shallow: wrapper functions load or forward arguments, invoke one builtin form, and return. DejaGNU inspects the emitted assembly rather than executing the code.

## Dependencies
Target gating is expressed through `/* { dg-require-effective-target power10_ok } */`. Compilation settings come from `/* { dg-options "-O2 -mdejagnu-cpu=power10" } */`.

## Integration Points
Backend integration is asserted through explicit assembler scans such as `{\mbrd\M`, `{\mxxbrd\M`.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile { target { lp64 } } } */`
- Options: `/* { dg-options "-O2 -mdejagnu-cpu=power10" } */`
- Target gates: `/* { dg-require-effective-target power10_ok } */`
- Assembler expectations: `{\mbrd\M`, `{\mxxbrd\M`
