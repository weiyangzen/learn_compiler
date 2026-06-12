# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/darwin-longlong.c

## Purpose

`darwin-longlong.c` is a PowerPC testsuite case that captures one target feature, regression, or code-generation expectation for GCC.

## Important APIs/Data Structures

Important local helpers/functions are msw, main.

## Control Flow

Control flow is centered in `main`, which initializes fixed inputs, invokes the targeted builtin or helper path, and aborts on the first mismatch. Several of the larger runnable cases factor comparison and debug-print helpers, but the pass/fail rule is still a straight-line expected-vs-actual check.

## Dependencies

Included headers: stdlib.h. Effective-target gates: dg-require-effective-target powerpc64 . Option dependencies: dg-options "-mdejagnu-cpu=G5" .

## Integration Points

The integration point is the Darwin-specific ABI implementation in GCC's PowerPC port. The source encodes a boundary case in layout, parameter passing, return-value handling, unwind metadata, or language-option defaults, and the testsuite checks that the produced object semantics stay stable.

## Risks

The main risk is silent semantic drift: a builtin could still compile while changing lane order, endian interpretation, rounding tolerance, or argument classification, and the fixed expected-value tables here are meant to catch exactly that.

## Test/Build Signals

Hardware/ABI gating: dg-require-effective-target powerpc64 . Compilation options: dg-options "-mdejagnu-cpu=G5" . Pass/fail comes from successful compilation or the runtime exit status of the produced program.
