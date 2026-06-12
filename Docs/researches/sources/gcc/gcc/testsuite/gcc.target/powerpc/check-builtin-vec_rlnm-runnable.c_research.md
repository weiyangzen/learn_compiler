# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/check-builtin-vec_rlnm-runnable.c

## Purpose

`check-builtin-vec_rlnm-runnable.c` exists to validate a PowerPC target-specific behavior. The file's own comments describe it as: Verify the vec_rlm and vec_rlmi builtins works correctly.

## Important APIs/Data Structures

The key tested API surface is vec_rlmi, vec_rlnm, vec_vrlnm. Important local helpers/functions are main.

## Control Flow

Control flow is centered in `main`, which initializes fixed inputs, invokes the targeted builtin or helper path, and aborts on the first mismatch. Several of the larger runnable cases factor comparison and debug-print helpers, but the pass/fail rule is still a straight-line expected-vs-actual check.

## Dependencies

Included headers: altivec.h, stdio.h, stdlib.h. Effective-target gates: dg-require-effective-target p9vector_hw . Option dependencies: dg-options "-O2 -mdejagnu-cpu=power9 -save-temps" .

## Integration Points

Integration is through GCC's PowerPC builtin tables and expander logic: the source uses the user-facing builtin or vector API, and the test asserts the backend lowers it to the intended ISA-specific instruction sequence or rejects it when the CPU/mode contract is not met.

## Risks

The main risk is silent semantic drift: a builtin could still compile while changing lane order, endian interpretation, rounding tolerance, or argument classification, and the fixed expected-value tables here are meant to catch exactly that.

## Test/Build Signals

Primary harness mode: dg-do run . Hardware/ABI gating: dg-require-effective-target p9vector_hw . Compilation options: dg-options "-O2 -mdejagnu-cpu=power9 -save-temps" . Final pass/fail signals come from: /* { dg-final { scan-assembler-times {\mvrldmi\M} 1 } } */.
