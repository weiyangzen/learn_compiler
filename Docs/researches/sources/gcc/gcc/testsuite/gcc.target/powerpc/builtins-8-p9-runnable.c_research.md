# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtins-8-p9-runnable.c

## Purpose

`builtins-8-p9-runnable.c` exercises PowerPC vector builtin coverage around vec_first_match_index, vec_first_match_or_eos_index, vec_first_mismatch_index, vec_first_mismatch_or_eos_index and checks that GCC either computes the expected runtime result or emits the intended instruction pattern.

## Important APIs/Data Structures

The key tested API surface is vec_first_match_index, vec_first_match_or_eos_index, vec_first_mismatch_index, vec_first_mismatch_or_eos_index. Important local helpers/functions are main.

## Control Flow

Control flow is centered in `main`, which initializes fixed inputs, invokes the targeted builtin or helper path, and aborts on the first mismatch. Several of the larger runnable cases factor comparison and debug-print helpers, but the pass/fail rule is still a straight-line expected-vs-actual check.

## Dependencies

Included headers: stdint.h, stdio.h, altivec.h, stdio.h, stdio.h. Effective-target gates: dg-require-effective-target p9vector_hw . Option dependencies: dg-options "-mdejagnu-cpu=power9 -O2" .

## Integration Points

Integration is through GCC's PowerPC builtin tables and expander logic: the source uses the user-facing builtin or vector API, and the test asserts the backend lowers it to the intended ISA-specific instruction sequence or rejects it when the CPU/mode contract is not met.

## Risks

The main risk is silent semantic drift: a builtin could still compile while changing lane order, endian interpretation, rounding tolerance, or argument classification, and the fixed expected-value tables here are meant to catch exactly that.

## Test/Build Signals

Primary harness mode: dg-do run . Hardware/ABI gating: dg-require-effective-target p9vector_hw . Compilation options: dg-options "-mdejagnu-cpu=power9 -O2" . Pass/fail comes from successful compilation or the runtime exit status of the produced program.
