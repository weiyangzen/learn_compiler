# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/block-move-2.c

## Purpose
This compile-only file checks how `-mblock-move-inline-limit` affects lowering of fixed-size `memcpy` calls.

## Important APIs/Data Structures
- Defined entry points: `cpy128`.
- Key builtins/intrinsics: None in this file.
- Data layout notes: State is minimal and mostly carried through local scalars and wrapper parameters.

## Control Flow
The control flow is intentionally shallow: wrapper functions load or forward arguments, invoke one builtin form, and return. DejaGNU inspects the emitted assembly rather than executing the code.

## Dependencies
Compilation settings come from `/* { dg-options "-O2 -mblock-move-inline-limit=128" } */`.

## Integration Points
Backend integration is asserted through explicit assembler scans such as `"memcpy"`.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile } */`
- Options: `/* { dg-options "-O2 -mblock-move-inline-limit=128" } */`
- Assembler expectations: `"memcpy"`
