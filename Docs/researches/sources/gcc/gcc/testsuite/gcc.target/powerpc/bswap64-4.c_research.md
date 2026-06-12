# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bswap64-4.c

## Purpose
This file checks PowerPC instruction selection for the `__builtin_bswap*` family under different widths and ISA levels.

## Important APIs/Data Structures
- Defined entry points: `swap_load`, `swap_reg`, `swap_store`.
- Key builtins/intrinsics: `__builtin_bswap64`.
- Data layout notes: State is minimal and mostly carried through local scalars and wrapper parameters.

## Control Flow
The control flow is intentionally shallow: wrapper functions load or forward arguments, invoke one builtin form, and return. DejaGNU inspects the emitted assembly rather than executing the code.

## Dependencies
Target gating is expressed through `/* { dg-skip-if "" { powerpc*-*-aix* } } */`; `/* { dg-require-effective-target ilp32 } */`. Compilation settings come from `/* { dg-options "-O2 -mpowerpc64" } */`; `being added on the command line after the dg-options -mpowerpc64.`.

## Integration Points
Backend integration is asserted through explicit assembler scans such as `"lwbrx" 2 { target { ! has_arch_pwr7`, `"stwbrx" 2 { target { ! has_arch_pwr7`, `"ldbrx" 1 { target has_arch_pwr7`, `"stdbrx" 1 { target has_arch_pwr7`.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile { target { powerpc*-*-* } } } */`
- Options: `/* { dg-options "-O2 -mpowerpc64" } */`; `being added on the command line after the dg-options -mpowerpc64.`
- Target gates: `/* { dg-skip-if "" { powerpc*-*-aix* } } */`; `/* { dg-require-effective-target ilp32 } */`
- Assembler expectations: `"lwbrx" 2 { target { ! has_arch_pwr7`, `"stwbrx" 2 { target { ! has_arch_pwr7`, `"ldbrx" 1 { target has_arch_pwr7`, `"stdbrx" 1 { target has_arch_pwr7`
