# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/darwin-split-ld-stret.c

## Purpose

`darwin-split-ld-stret.c` exists to validate a PowerPC target-specific behavior. The file's own comments describe it as: Check for Darwin m64 that we do not try to pass & return by value for a struct exceeding the number of arg FPRs (the struct here straddles the split-point).

## Important APIs/Data Structures

Notable local data structures or type aliases include exceeding, here, struct. Important local helpers/functions are foo, main.

## Control Flow

Control flow is centered in `main`, which initializes fixed inputs, invokes the targeted builtin or helper path, and aborts on the first mismatch. Several of the larger runnable cases factor comparison and debug-print helpers, but the pass/fail rule is still a straight-line expected-vs-actual check.

## Dependencies

The file has no external library dependency beyond the default C environment and the DejaGnu target/option settings encoded in its leading directives.

## Integration Points

The integration point is the Darwin-specific ABI implementation in GCC's PowerPC port. The source encodes a boundary case in layout, parameter passing, return-value handling, unwind metadata, or language-option defaults, and the testsuite checks that the produced object semantics stay stable.

## Risks

The main risk is silent semantic drift: a builtin could still compile while changing lane order, endian interpretation, rounding tolerance, or argument classification, and the fixed expected-value tables here are meant to catch exactly that.

## Test/Build Signals

Pass/fail comes from successful compilation or the runtime exit status of the produced program.
