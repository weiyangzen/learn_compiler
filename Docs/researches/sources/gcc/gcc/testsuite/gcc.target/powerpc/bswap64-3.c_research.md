# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bswap64-3.c

## Purpose
This file checks PowerPC instruction selection for the `__builtin_bswap*` family under different widths and ISA levels.

## Important APIs/Data Structures
- Defined entry points: `load_bswap64`, `store_bswap64`.
- Key builtins/intrinsics: `__builtin_bswap64`.
- Data layout notes: State is minimal and mostly carried through local scalars and wrapper parameters.

## Control Flow
The control flow is intentionally shallow: wrapper functions load or forward arguments, invoke one builtin form, and return. DejaGNU inspects the emitted assembly rather than executing the code.

## Dependencies
Target gating is expressed through `/* { dg-require-effective-target lp64 } */`; `/* { dg-require-effective-target powerpc_ppu_ok } */`. Compilation settings come from `/* { dg-options "-O2 -mdejagnu-cpu=cell" } */`.

## Integration Points
Backend integration is asserted through explicit assembler scans such as `"ldbrx"`, `"stdbrx"`.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile { target { powerpc*-*-* } } } */`
- Options: `/* { dg-options "-O2 -mdejagnu-cpu=cell" } */`
- Target gates: `/* { dg-require-effective-target lp64 } */`; `/* { dg-require-effective-target powerpc_ppu_ok } */`
- Assembler expectations: `"ldbrx"`, `"stdbrx"`
