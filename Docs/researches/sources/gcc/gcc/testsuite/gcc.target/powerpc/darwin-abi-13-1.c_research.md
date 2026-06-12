# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/darwin-abi-13-1.c

## Purpose

`darwin-abi-13-1.c` is a Darwin ABI regression test that freezes one concrete structure layout or call-lowering rule with compile-time checks or assembly matching.

## Important APIs/Data Structures

The file is mostly declarative; its important structures are the local declarations themselves and the DejaGnu directives that constrain how GCC must compile them.

## Control Flow

There is no dynamic execution path. The translation unit relies on type definitions plus negative-size array guards so that compilation itself fails if Darwin layout rules change.

## Dependencies

Included headers: darwin-structs-0.h. Effective-target gates: dg-require-effective-target ilp32 . Option dependencies: dg-options "-Wno-long-long" . It also depends on the local `darwin-structs-0.h` definitions for shared record layouts.

## Integration Points

The integration point is the Darwin-specific ABI implementation in GCC's PowerPC port. The source encodes a boundary case in layout, parameter passing, return-value handling, unwind metadata, or language-option defaults, and the testsuite checks that the produced object semantics stay stable.

## Risks

The biggest risk is pattern fragility. Many assertions are tied to exact instruction mnemonics or dump substrings, so harmless backend reshaping can fail the test if GCC still produces correct code through a different but equivalent sequence. For the ABI layout files, any unnoticed padding or alignment change would break binary compatibility rather than just code quality.

## Test/Build Signals

Hardware/ABI gating: dg-require-effective-target ilp32 . Compilation options: dg-options "-Wno-long-long" . Pass/fail comes from successful compilation or the runtime exit status of the produced program.
