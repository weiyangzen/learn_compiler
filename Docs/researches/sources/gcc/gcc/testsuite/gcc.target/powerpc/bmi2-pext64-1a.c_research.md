# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bmi2-pext64-1a.c

## Purpose
This compile-only file locks down instruction selection for a PowerPC lowering of a BMI2 intrinsic or helper pattern.

## Important APIs/Data Structures
- Defined entry points: `test__pexp_cmask_u64`.
- Key builtins/intrinsics: `_pext_u64`.
- Data layout notes: Fixed arrays hold input fixtures or expected lane patterns.

## Control Flow
The control flow is intentionally shallow: wrapper functions load or forward arguments, invoke one builtin form, and return. DejaGNU inspects the emitted assembly rather than executing the code.

## Dependencies
Headers: `x86intrin.h`. Target gating is expressed through `/* { dg-skip-if "" { powerpc*-*-darwin* } } */`; `/* { dg-require-effective-target lp64 } */`; `/* { dg-require-effective-target powerpc_vsx } */`. Compilation settings come from `/* { dg-options "-O3 -mdejagnu-cpu=power7" } */`.

## Integration Points
The file integrates with the shared BMI2 harness by exporting `bmi2_test()` in a runnable configuration. Backend integration is asserted through explicit assembler scans such as `"bpermd" 4`, `"popcntd"`, `"cntlzd"`.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern. The BMI/BMI2 files depend on PowerPC support for x86 compatibility intrinsics plus effective-target gating that matches the lowering path in practice.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile } */`
- Options: `/* { dg-options "-O3 -mdejagnu-cpu=power7" } */`
- Target gates: `/* { dg-skip-if "" { powerpc*-*-darwin* } } */`; `/* { dg-require-effective-target lp64 } */`; `/* { dg-require-effective-target powerpc_vsx } */`
- Assembler expectations: `"bpermd" 4`, `"popcntd"`, `"cntlzd"`
