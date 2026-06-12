# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/darwin-save-world-1.c

## Purpose

`darwin-save-world-1.c` exists to validate a PowerPC target-specific behavior. The file's own comments describe it as: With altivec turned on, Darwin wants to save the world but we did not mark lr as being saved any more as saving the lr is not needed for saving altivec registers.

## Important APIs/Data Structures

Important local helpers/functions are main, __attribute__.

## Control Flow

Control flow is centered in `main`, which initializes fixed inputs, invokes the targeted builtin or helper path, and aborts on the first mismatch. Several of the larger runnable cases factor comparison and debug-print helpers, but the pass/fail rule is still a straight-line expected-vs-actual check.

## Dependencies

Effective-target gates: dg-require-effective-target powerpc_altivec . Option dependencies: dg-options "-maltivec" .

## Integration Points

The integration point is the Darwin-specific ABI implementation in GCC's PowerPC port. The source encodes a boundary case in layout, parameter passing, return-value handling, unwind metadata, or language-option defaults, and the testsuite checks that the produced object semantics stay stable.

## Risks

The main risk is silent semantic drift: a builtin could still compile while changing lane order, endian interpretation, rounding tolerance, or argument classification, and the fixed expected-value tables here are meant to catch exactly that.

## Test/Build Signals

Hardware/ABI gating: dg-require-effective-target powerpc_altivec . Compilation options: dg-options "-maltivec" . Pass/fail comes from successful compilation or the runtime exit status of the produced program.
