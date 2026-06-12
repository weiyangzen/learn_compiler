# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bool.c

## Purpose
This compile-only test checks that scalar boolean algebra maps to the expected PowerPC logical instructions.

## Important APIs/Data Structures
- Defined entry points: `op1`, `op2`, `op3`.
- Key builtins/intrinsics: None in this file.
- Data layout notes: State is minimal and mostly carried through local scalars and wrapper parameters.

## Control Flow
The control flow is intentionally shallow: wrapper functions load or forward arguments, invoke one builtin form, and return. DejaGNU inspects the emitted assembly rather than executing the code.

## Dependencies
Compilation settings come from `/* { dg-options "-O2" } */`.

## Integration Points
Backend integration is asserted through explicit assembler scans such as `"eqv"`, `"nand"`, `"nor"`.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile { target { powerpc*-*-* } } } */`
- Options: `/* { dg-options "-O2" } */`
- Assembler expectations: `"eqv"`, `"nand"`, `"nor"`
