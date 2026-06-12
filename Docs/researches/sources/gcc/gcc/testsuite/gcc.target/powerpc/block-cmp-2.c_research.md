# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/block-cmp-2.c

## Purpose
This file checks how the PowerPC backend lowers fixed-size `memcmp`, including when it inlines the compare, uses overlap-aware loads, or falls back to the library call path.

## Important APIs/Data Structures
- Defined entry points: `foo`.
- Key builtins/intrinsics: `__builtin_memcmp`.
- Data layout notes: Fixed arrays hold input fixtures or expected lane patterns.

## Control Flow
The control flow is intentionally shallow: wrapper functions load or forward arguments, invoke one builtin form, and return. DejaGNU inspects the emitted assembly rather than executing the code.

## Dependencies
Target gating is expressed through `/* { dg-require-effective-target opt_mstrict_align } */`. Compilation settings come from `/* { dg-options "-O2 -mstrict-align" } */`.

## Integration Points
Backend integration is asserted through explicit assembler scans such as `{\mb[l]? memcmp\M} 1`.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile } */`
- Options: `/* { dg-options "-O2 -mstrict-align" } */`
- Target gates: `/* { dg-require-effective-target opt_mstrict_align } */`
- Assembler expectations: `{\mb[l]? memcmp\M} 1`
