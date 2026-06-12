# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/clone2.c

## Purpose

`clone2.c` is a PowerPC testsuite case that captures one target feature, regression, or code-generation expectation for GCC.

## Important APIs/Data Structures

Important local helpers/functions are __attribute__, main.

## Control Flow

Control flow is centered in `main`, which initializes fixed inputs, invokes the targeted builtin or helper path, and aborts on the first mismatch. Several of the larger runnable cases factor comparison and debug-print helpers, but the pass/fail rule is still a straight-line expected-vs-actual check.

## Dependencies

Included headers: stddef.h, stdlib.h. Effective-target gates: dg-require-effective-target ppc_cpu_supports_hw . Option dependencies: dg-options "-mvsx -O2" .

## Integration Points

This file integrates with GCC's function multi-versioning support. `target_clones` drives clone emission and, on supported Linux targets, IFUNC-style dispatch or separate symbol bodies that are then inspected in the generated assembly or exercised at runtime.

## Risks

The main risk is silent semantic drift: a builtin could still compile while changing lane order, endian interpretation, rounding tolerance, or argument classification, and the fixed expected-value tables here are meant to catch exactly that.

## Test/Build Signals

Hardware/ABI gating: dg-require-effective-target ppc_cpu_supports_hw . Compilation options: dg-options "-mvsx -O2" . Pass/fail comes from successful compilation or the runtime exit status of the produced program.
