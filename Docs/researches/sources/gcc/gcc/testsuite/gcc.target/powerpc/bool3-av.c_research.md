# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bool3-av.c

## Purpose
This compile-only wrapper instantiates `bool3.h` for a specific register file and CPU level to check where 128-bit logical operations execute.

## Important APIs/Data Structures
- Defined entry points: No standalone entry points are defined in this file; it is intended to be included or consumed by another testsuite translation unit.
- Key builtins/intrinsics: None in this file.
- Data layout notes: Altivec/VSX vector lane types are central to the test. 128-bit scalar or vector forms are part of the coverage surface. Fixed arrays hold input fixtures or expected lane patterns.

## Control Flow
There is effectively no runtime control flow here; the translation unit exists to compile under specific target options and satisfy final scan directives.

## Dependencies
Headers: `bool3.h`. Target gating is expressed through `/* { dg-skip-if "" { powerpc*-*-darwin* } } */`; `/* { dg-require-effective-target powerpc_altivec } */`. Compilation settings come from `/* { dg-options "-O2 -mdejagnu-cpu=power6 -mabi=altivec -maltivec -mno-vsx" } */`.

## Integration Points
Shared local helpers are pulled in through `bool3.h`. Backend integration is asserted through explicit assembler scans such as `"\[ \t\]and "`, `"\[ \t\]or "`, `"\[ \t\]xor "`, `"\[ \t\]nor "`, `"\[ \t\]andc "`, `"\[ \t\]vand "`.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern. The file depends on 128-bit type support, ABI details, and exact bit-level layout assumptions.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile { target { powerpc*-*-* && lp64 } } } */`
- Options: `/* { dg-options "-O2 -mdejagnu-cpu=power6 -mabi=altivec -maltivec -mno-vsx" } */`
- Target gates: `/* { dg-skip-if "" { powerpc*-*-darwin* } } */`; `/* { dg-require-effective-target powerpc_altivec } */`
- Assembler expectations: `"\[ \t\]and "`, `"\[ \t\]or "`, `"\[ \t\]xor "`, `"\[ \t\]nor "`, `"\[ \t\]andc "`, `"\[ \t\]vand "`, `"\[ \t\]vandc "`, `"\[ \t\]vor "`
