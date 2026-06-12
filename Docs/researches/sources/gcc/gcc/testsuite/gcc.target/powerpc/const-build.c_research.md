# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/const-build.c

## Purpose

`const-build.c` exists to validate a PowerPC target-specific behavior. The file's own comments describe it as: Verify that two instructions are successfully used to build constants. One insn is li or lis, another is rotate: rldicl, rldicr or rldic.

## Important APIs/Data Structures

The key tested API surface is __builtin_abort. Notable local data structures or type aliases include fun. Important local helpers/functions are li_rotldi_1, li_rotldi_2, li_rotldi_3, li_rotldi_4, lis_rotldi_5, lis_rotldi_6, li_rldicl_7, li_rldicl_8, lis_rldicl_9, li_rldicr_10, and 7 more.

## Control Flow

Control flow is centered in `main`, which initializes fixed inputs, invokes the targeted builtin or helper path, and aborts on the first mismatch. Several of the larger runnable cases factor comparison and debug-print helpers, but the pass/fail rule is still a straight-line expected-vs-actual check.

## Dependencies

Effective-target gates: dg-require-effective-target has_arch_ppc64 . Option dependencies: dg-options "-O2 -save-temps" .

## Integration Points

The source integrates with the GCC testsuite by presenting a compact reproducer for one PowerPC backend behavior. DejaGnu compiles, assembles, links, or runs the file under the encoded target options and then matches the expected low-level signal.

## Risks

The main risk is silent semantic drift: a builtin could still compile while changing lane order, endian interpretation, rounding tolerance, or argument classification, and the fixed expected-value tables here are meant to catch exactly that.

## Test/Build Signals

Primary harness mode: dg-do run . Hardware/ABI gating: dg-require-effective-target has_arch_ppc64 . Compilation options: dg-options "-O2 -save-temps" . Final pass/fail signals come from: /* { dg-final { scan-assembler-times {\mrotldi\M} 6 } } */, /* { dg-final { scan-assembler-times {\mrldicl\M} 3 } } */, /* { dg-final { scan-assembler-times {\mrldicr\M} 3 } } */, /* { dg-final { scan-assembler-times {\mrldic\M} 4 } } */.
