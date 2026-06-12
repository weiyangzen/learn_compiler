# Research: sources/gcc/gcc/testsuite/gcc.target/arm/eabi1.c

## Purpose
This file acts as a runtime regression or behavior check.

## Important APIs/Data Structures
Direct includes: <stdio.h>, <stdlib.h>, <math.h>.
Defined functions/symbol entry points: signof, main.
Externally referenced calls or builtin-like entry points: decl_float, add, div, mul, neg, rsub, sub, cmpeq, cmplt, cmple (+71 more).
Macro surface used by the test: PCS, decl_float, eq, ieq, ueq, leq, uleq, feq, deq, NUM_CMP_VALUES (+2 more).
Compiler/runtime builtins or ABI hooks touched here: __aeabi_i2, __aeabi_ui2, __aeabi_l2, __aeabi_ul2, __aeabi_d2f, __aeabi_f2d, __aeabi_lmul, __aeabi_llsl, __aeabi_llsr, __aeabi_lasr, __aeabi_lcmp, __aeabi_ulcmp (+46 more).
Notable target-specific mechanisms: abort-based failure path.

## Control Flow
Primary control flow is split across: `signof`, `main`.
Loop constructs are present and are part of what the test is trying to preserve, optimize, or map onto target-specific instructions.
Conditional branches are explicit in the source, often to encourage a specific conditional instruction sequence, compare folding, or IT-block layout.
Runtime variants use `abort` as the failure sink; success is silent and returns normally from `main` or the checked helper.

## Dependencies
Harness directives in play: `dg-do` x1, `dg-options` x1.
Source-level dependencies are limited to the direct includes listed above; several wrappers rely on shared `.x` fragments or local helper files for the actual test body.

## Integration Points
Integrates directly with GCC testsuite machinery: the source drives compilation and the dejagnu directives decide pass/fail from produced artifacts.

## Risks
Runtime coverage is narrow and usually asserts only representative values or simple invariants; regressions outside those cases may go unnoticed.

## Test/Build Signals
Primary harness action: `dg-do run { target arm_eabi }`.
Build knobs are encoded directly in the source via: `dg-options ""`.
