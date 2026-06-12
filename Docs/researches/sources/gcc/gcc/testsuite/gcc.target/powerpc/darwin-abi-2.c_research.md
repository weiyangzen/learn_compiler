# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/darwin-abi-2.c

## Purpose

`darwin-abi-2.c` exists to validate a PowerPC target-specific behavior. The file's own comments describe it as: You might think you'd need -maltivec for this, but actually you don't; GCC will happily do everything in GPRs, and it still tests that the ABI is correct.

## Important APIs/Data Structures

Important local helpers/functions are main.

## Control Flow

Control flow is centered in `main`, which initializes fixed inputs, invokes the targeted builtin or helper path, and aborts on the first mismatch. Several of the larger runnable cases factor comparison and debug-print helpers, but the pass/fail rule is still a straight-line expected-vs-actual check.

## Dependencies

Included headers: stdio.h, stdlib.h.

## Integration Points

The integration point is the Darwin-specific ABI implementation in GCC's PowerPC port. The source encodes a boundary case in layout, parameter passing, return-value handling, unwind metadata, or language-option defaults, and the testsuite checks that the produced object semantics stay stable.

## Risks

The main risk is silent semantic drift: a builtin could still compile while changing lane order, endian interpretation, rounding tolerance, or argument classification, and the fixed expected-value tables here are meant to catch exactly that. For the ABI layout files, any unnoticed padding or alignment change would break binary compatibility rather than just code quality.

## Test/Build Signals

Pass/fail comes from successful compilation or the runtime exit status of the produced program.
