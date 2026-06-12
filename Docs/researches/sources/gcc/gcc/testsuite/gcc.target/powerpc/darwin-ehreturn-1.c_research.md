# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/darwin-ehreturn-1.c

## Purpose

`darwin-ehreturn-1.c` exists to validate a PowerPC target-specific behavior. The file's own comments describe it as: Verify that on Darwin, even with -mcpu=G3, __builtin_eh_return saves Altivec registers using save_world, and reports their location in its EH information.

## Important APIs/Data Structures

The key tested API surface is __builtin_eh_return, __builtin_unwind_init. Important local helpers/functions are foo.

## Control Flow

Control flow is intentionally minimal. The test exposes a small function or declaration pattern that drives one optimizer/backend decision, and the final DejaGnu checks validate the resulting dump or assembly.

## Dependencies

Effective-target gates: dg-require-effective-target ilp32 . Option dependencies: dg-options "-mdejagnu-cpu=G3 -funwind-tables" .

## Integration Points

The integration point is the Darwin-specific ABI implementation in GCC's PowerPC port. The source encodes a boundary case in layout, parameter passing, return-value handling, unwind metadata, or language-option defaults, and the testsuite checks that the produced object semantics stay stable.

## Risks

The biggest risk is pattern fragility. Many assertions are tied to exact instruction mnemonics or dump substrings, so harmless backend reshaping can fail the test if GCC still produces correct code through a different but equivalent sequence.

## Test/Build Signals

Hardware/ABI gating: dg-require-effective-target ilp32 . Compilation options: dg-options "-mdejagnu-cpu=G3 -funwind-tables" . Final pass/fail signals come from: /* { dg-final { scan-assembler "bl save_world" } } */, /* { dg-final { scan-assembler ".byte\t0x6b" } } */.
