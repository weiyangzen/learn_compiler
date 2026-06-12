# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/block-cmp-1.c

## Purpose
This file checks how the PowerPC backend lowers fixed-size `memcmp`, including when it inlines the compare, uses overlap-aware loads, or falls back to the library call path.

## Important APIs/Data Structures
- Defined entry points: `foo`.
- Key builtins/intrinsics: `__builtin_memcmp`.
- Data layout notes: Fixed arrays hold input fixtures or expected lane patterns.

## Control Flow
The control flow is intentionally shallow: wrapper functions load or forward arguments, invoke one builtin form, and return. DejaGNU inspects the emitted assembly rather than executing the code.

## Dependencies
Target gating is expressed through `/* { dg-skip-if "" { has_arch_ppc64 && ilp32 } } */`. Compilation settings come from `/* { dg-options "-O2 -mdejagnu-cpu=power8 -mno-vsx" } */`.

## Integration Points
Backend integration is asserted through explicit assembler scans such as `{\mb[l]? memcmp\M`.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile } */`
- Options: `/* { dg-options "-O2 -mdejagnu-cpu=power8 -mno-vsx" } */`
- Target gates: `/* { dg-skip-if "" { has_arch_ppc64 && ilp32 } } */`
- Assembler expectations: `{\mb[l]? memcmp\M`
