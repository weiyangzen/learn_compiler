# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bool2-p5.c

## Purpose
This compile-only wrapper instantiates `bool2.h` under a specific CPU/vector configuration to verify the chosen instruction family for 128-bit logical operations.

## Important APIs/Data Structures
- Defined entry points: No standalone entry points are defined in this file; it is intended to be included or consumed by another testsuite translation unit.
- Key builtins/intrinsics: None in this file.
- Data layout notes: Fixed arrays hold input fixtures or expected lane patterns.

## Control Flow
There is effectively no runtime control flow here; the translation unit exists to compile under specific target options and satisfy final scan directives.

## Dependencies
Headers: `bool2.h`. Target gating is expressed through `/* { dg-skip-if "" { powerpc*-*-darwin* } } */`; `/* { dg-require-effective-target powerpc_altivec } */`. Compilation settings come from `/* { dg-options "-O2 -mdejagnu-cpu=power5 -mabi=altivec -mno-altivec -mno-vsx" } */`.

## Integration Points
Shared local helpers are pulled in through `bool2.h`. Backend integration is asserted through explicit assembler scans such as `"\[ \t\]and "`, `"\[ \t\]or "`, `"\[ \t\]xor "`, `"\[ \t\]nor "`, `"\[ \t\]andc "`, `"\[ \t\]eqv "`.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile { target { powerpc*-*-* } } } */`
- Options: `/* { dg-options "-O2 -mdejagnu-cpu=power5 -mabi=altivec -mno-altivec -mno-vsx" } */`
- Target gates: `/* { dg-skip-if "" { powerpc*-*-darwin* } } */`; `/* { dg-require-effective-target powerpc_altivec } */`
- Assembler expectations: `"\[ \t\]and "`, `"\[ \t\]or "`, `"\[ \t\]xor "`, `"\[ \t\]nor "`, `"\[ \t\]andc "`, `"\[ \t\]eqv "`, `"\[ \t\]orc "`, `"\[ \t\]nand "`
