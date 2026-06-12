# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/attribute-riscv_vector_cc-callee-saved.c

## Purpose
This compile-only test checks where the `riscv_vector_cc` attribute causes `.variant_cc` symbol tagging and where it should not.

## Important APIs/Data Structures
The relevant declarations are vector-CC `bar1`, normal `bar2`, vector-CC wrappers `foo1`/`foo2`, and normal wrapper `foo3`. `foo2` also includes a local fixed-size stack object to force a more realistic body.

## Control Flow
Each wrapper performs a single call. The post-compile checks then assert that `bar1`, `foo1`, and `foo2` receive `.variant_cc`, while `bar2` and `foo3` do not.

## Dependencies
This file depends only on target options and assembler scans; it does not need `riscv_vector.h` because the attribute alone is under test.

## Integration Points
It verifies that attribute-driven calling-convention metadata propagates to the right functions even when the signature itself uses plain scalar types.

## Risks
If attribute propagation is wrong, mixed-translation-unit code can silently disagree on the call ABI for a symbol even though the source-level annotations look correct.

## Test/Build Signals
mode: compile  options: "-march=rv64gcv -mabi=lp64d" 
