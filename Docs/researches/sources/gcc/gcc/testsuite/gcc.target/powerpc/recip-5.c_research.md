# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/recip-5.c

## Purpose
Compile or run test centered on builtin handling, especially __builtin_altivec_vrecipdivfp, __builtin_recipdiv, __builtin_recipdivf, and 2 more. This file participates in the reciprocal-estimate accuracy suite, where templates are specialized for float and double data sets. It is primarily a compile/link regression, so the observable behavior is whether GCC accepts the source and produces the expected diagnostics, dumps, or assembler patterns.

## Important APIs/Data Structures
Defined functions: vec_f_recip, vec_d_recip, vec_f_div, vec_f_div2, vec_f_div53, vec_d_div, vec_d_div2, vec_d_div53. Builtin surface: __builtin_altivec_vrecipdivfp, __builtin_recipdiv, __builtin_recipdivf, __builtin_vsx_xvrecipdivdp, __builtin_vsx_xvrecipdivsp. Preprocessor controls include SIZE.

## Control Flow
Control flow is organized around helper routine(s) vec_f_recip, vec_d_recip, vec_f_div, vec_f_div2, vec_f_div53, vec_d_div, vec_d_div2, vec_d_div53; for compile-only tests the harness mainly observes whether GCC lowers those routines as intended. The file contains 8 explicit loop construct(s), which signals repeated data-path processing such as vector walks, reciprocal checks, or exhaustive pattern instantiation.

## Dependencies
System/header dependencies: altivec.h. Harness dependencies: modes=compile { target { powerpc*-*-*; options=-O3 -ftree-vectorize -mrecip=all -ffast-math -mdejagnu-cpu=power7 -fno-unroll-loops; requires=powerpc_vsx; final_scans=12.

## Integration Points
It integrates directly with AltiVec/VSX header semantics, so predefined architecture macros and overloaded vector builtins are part of the contract. The broader testsuite sees this file mainly through final scan directives rather than external callers; textual backend output is the integration boundary.

## Risks
Multiple exact scan assertions make the test brittle to benign instruction-selection churn, scheduling changes, or dump-format edits.

## Test/Build Signals
Build/test signals come from these directives: modes=compile { target { powerpc*-*-*; options=-O3 -ftree-vectorize -mrecip=all -ffast-math -mdejagnu-cpu=power7 -fno-unroll-loops; requires=powerpc_vsx; final_scans=12. Passing means compilation or linking succeeds under the encoded target constraints and all final scan assertions match the produced output.

