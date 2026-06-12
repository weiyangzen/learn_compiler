# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/darwin-abi-11.c

## Purpose

`darwin-abi-11.c` is a Darwin ABI regression test that freezes one concrete structure layout or call-lowering rule with compile-time checks or assembly matching.

## Important APIs/Data Structures

Notable local data structures or type aliases include A, D, E, y.

## Control Flow

There is no dynamic execution path. The translation unit relies on type definitions plus negative-size array guards so that compilation itself fails if Darwin layout rules change.

## Dependencies

Effective-target gates: dg-require-effective-target ilp32 . Option dependencies: dg-options "-Wno-long-long" .

## Integration Points

The integration point is the Darwin-specific ABI implementation in GCC's PowerPC port. The source encodes a boundary case in layout, parameter passing, return-value handling, unwind metadata, or language-option defaults, and the testsuite checks that the produced object semantics stay stable.

## Risks

The biggest risk is pattern fragility. Many assertions are tied to exact instruction mnemonics or dump substrings, so harmless backend reshaping can fail the test if GCC still produces correct code through a different but equivalent sequence. For the ABI layout files, any unnoticed padding or alignment change would break binary compatibility rather than just code quality.

## Test/Build Signals

Hardware/ABI gating: dg-require-effective-target ilp32 . Compilation options: dg-options "-Wno-long-long" . Pass/fail comes from successful compilation or the runtime exit status of the produced program.
