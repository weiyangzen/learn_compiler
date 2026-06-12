# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtins-6-p9-runnable.c

## Purpose

`builtins-6-p9-runnable.c` exercises PowerPC vector builtin coverage around vec_xl_len, vec_xl_len_r, vec_xst_len and checks that GCC either computes the expected runtime result or emits the intended instruction pattern.

## Important APIs/Data Structures

The key tested API surface is vec_xl_len, vec_xl_len_r, vec_xst_len. Notable local data structures or type aliases include union. Important local helpers/functions are result_wrong_sc, result_wrong_uc, result_wrong_us, result_wrong_ss, result_wrong_ui, result_wrong_ull, result_wrong_sll, result_wrong_si, result_wrong_u128, result_wrong_s128, and 4 more.

## Control Flow

Control flow is centered in `main`, which initializes fixed inputs, invokes the targeted builtin or helper path, and aborts on the first mismatch. Several of the larger runnable cases factor comparison and debug-print helpers, but the pass/fail rule is still a straight-line expected-vs-actual check.

## Dependencies

Included headers: stdint.h, stdio.h, inttypes.h, altivec.h, stdio.h. Effective-target gates: dg-require-effective-target p9vector_hw , dg-require-effective-target int128 . Option dependencies: dg-options "-mdejagnu-cpu=power9 -O2" .

## Integration Points

Integration is through GCC's PowerPC builtin tables and expander logic: the source uses the user-facing builtin or vector API, and the test asserts the backend lowers it to the intended ISA-specific instruction sequence or rejects it when the CPU/mode contract is not met.

## Risks

The main risk is silent semantic drift: a builtin could still compile while changing lane order, endian interpretation, rounding tolerance, or argument classification, and the fixed expected-value tables here are meant to catch exactly that.

## Test/Build Signals

Primary harness mode: dg-do run . Hardware/ABI gating: dg-require-effective-target p9vector_hw , dg-require-effective-target int128 . Compilation options: dg-options "-mdejagnu-cpu=power9 -O2" . Pass/fail comes from successful compilation or the runtime exit status of the produced program.
