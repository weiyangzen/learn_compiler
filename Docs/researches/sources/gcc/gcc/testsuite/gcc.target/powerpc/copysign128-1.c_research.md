# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/copysign128-1.c

## Purpose

`copysign128-1.c` is a PowerPC testsuite case that captures one target feature, regression, or code-generation expectation for GCC.

## Important APIs/Data Structures

The key tested API surface is __builtin_copysignq. Notable local data structures or type aliases include unsigned, union. Important local helpers/functions are main.

## Control Flow

Control flow is centered in `main`, which initializes fixed inputs, invokes the targeted builtin or helper path, and aborts on the first mismatch. Several of the larger runnable cases factor comparison and debug-print helpers, but the pass/fail rule is still a straight-line expected-vs-actual check.

## Dependencies

Option dependencies: dg-options "-mfloat128 -mvsx" .

## Integration Points

The source integrates with the GCC testsuite by presenting a compact reproducer for one PowerPC backend behavior. DejaGnu compiles, assembles, links, or runs the file under the encoded target options and then matches the expected low-level signal.

## Risks

The main risk is silent semantic drift: a builtin could still compile while changing lane order, endian interpretation, rounding tolerance, or argument classification, and the fixed expected-value tables here are meant to catch exactly that.

## Test/Build Signals

Compilation options: dg-options "-mfloat128 -mvsx" . Pass/fail comes from successful compilation or the runtime exit status of the produced program.
