# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/while_9.c

Observed source facts: functions/macros include `T, ADD_LOOP` and `ADD_LOOP, TEST_ALL`. Target/build context: dg-do compile ; dg-options "-O2 -ftree-vectorize -msve-vector-bits=scalable -fno-vect-cost-model" .

## Purpose
This file checks how GCC lowers vectorized counted loops to SVE `whilelo`/`ptrue` style control. `while_9.c` focuses on fixed trip count `16` loops and the interaction between type width, vector length assumptions, and loop trip representation.

## Important APIs/Data Structures
The source is almost entirely macro-driven: `ADD_LOOP` synthesizes per-type functions and `TEST_ALL` expands that generator across integer or floating-point element widths. Functions are marked `noinline` and `noclone` so the emitted assembly remains stable enough for regex-based checks.

## Control Flow
Each generated function increments array elements in a single canonical `for` loop. The tests never execute at runtime; instead, the final assembler scans verify whether GCC used `whilelo`, `ptrue`, direct scalar loads like `ldr d/q`, or decrement helpers such as `uqdec` for the chosen configuration.

## Dependencies
The file depends on `<stdint.h>`, the AArch64 vectorizer, and the specific `-msve-vector-bits`, `-ftree-vectorize`, or `-fno-vect-cost-model` options embedded in the dejagnu directives. No additional project-local helpers are required.

## Integration Points
These tests cover the boundary between loop-vectorization planning and SVE loop-control emission. They verify which predicate setup strategy the compiler picks for signed vs unsigned induction variables, scalable vs fixed vector bits, and short constant trip counts that may collapse into a single predicate setup.

## Risks
The checks are highly code-shape dependent. Legitimate scheduling or register-allocation changes can affect exact instruction counts, while incorrect lowering can break tail handling, choose the wrong induction width, or miss profitable fixed-trip shortcuts.

## Test/Build Signals
- `dg-do compile `
