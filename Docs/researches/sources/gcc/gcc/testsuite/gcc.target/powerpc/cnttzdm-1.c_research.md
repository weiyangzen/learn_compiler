# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/cnttzdm-1.c

## Purpose

`cnttzdm-1.c` is a PowerPC testsuite case that captures one target feature, regression, or code-generation expectation for GCC.

## Important APIs/Data Structures

The key tested API surface is __builtin_cnttzdm. Important local helpers/functions are do_cnttzdm, main.

## Control Flow

Control flow is centered in `main`, which initializes fixed inputs, invokes the targeted builtin or helper path, and aborts on the first mismatch. Several of the larger runnable cases factor comparison and debug-print helpers, but the pass/fail rule is still a straight-line expected-vs-actual check.

## Dependencies

Effective-target gates: dg-require-effective-target power10_ok , dg-require-effective-target lp64 . Option dependencies: dg-options "-mdejagnu-cpu=power10" .

## Integration Points

Integration is through GCC's PowerPC builtin tables and expander logic: the source uses the user-facing builtin or vector API, and the test asserts the backend lowers it to the intended ISA-specific instruction sequence or rejects it when the CPU/mode contract is not met.

## Risks

The main risk is silent semantic drift: a builtin could still compile while changing lane order, endian interpretation, rounding tolerance, or argument classification, and the fixed expected-value tables here are meant to catch exactly that.

## Test/Build Signals

Hardware/ABI gating: dg-require-effective-target power10_ok , dg-require-effective-target lp64 . Compilation options: dg-options "-mdejagnu-cpu=power10" . Pass/fail comes from successful compilation or the runtime exit status of the produced program.
