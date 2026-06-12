# Research: sources/gcc/gcc/testsuite/gcc.target/s390/nearestint-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `nearestint-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Since z196 the nearest integer functions can be expanded to single instructions. Its main purpose is to lock down nearest-integer rounding builtins and their interaction with S/390 floating-point instructions. The concrete callable surface in this file is `my_ceilf`, `my_ceil`, `my_ceill`, `my_floorf`, `my_floor`, `my_floorl`, `my_truncf`, `my_trunc`, `my_truncl`, `my_nearbyintf`, `my_nearbyint`, `my_nearbyintl`, and 3 more. Scenario-shaping options include `-O3 -march=z196 -mzarch`.

## Important APIs/data structures
Defined entry points include `my_ceilf`, `my_ceil`, `my_ceill`, `my_floorf`, `my_floor`, `my_floorl`, `my_truncf`, `my_trunc`, `my_truncl`, `my_nearbyintf`, `my_nearbyint`, `my_nearbyintl`, `my_rintf`, `my_rint`, and 1 more.

## Control flow
The source keeps control flow shallow because the final observable result is the generated code or compiler diagnostic, not a rich runtime algorithm. Raw source flow markers include 15 `return` site(s). Named functions participating directly are `my_ceilf`, `my_ceil`, `my_ceill`, `my_floorf`, `my_floor`, `my_floorl`, `my_truncf`, `my_trunc`, `my_truncl`, `my_nearbyintf`, `my_nearbyint`, `my_nearbyintl`, `my_rintf`, `my_rint`, and 1 more. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `fiebr\t`, `fidbr\t`, `fixbr\t`, `fiebra\t`, `fidbra\t`, `fixbra\t`.

## Dependencies
DejaGNU drives it with mode `compile`. Compiler-option dependencies include `-O3 -march=z196 -mzarch`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `fiebr\t`, `fidbr\t`, `fixbr\t`, `fiebra\t`, `fidbra\t`, `fixbra\t`, which ties the test directly to S/390 lowering details.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. Floating-point and transactional tests are especially sensitive to subtle semantic changes because they are checking backend lowering that must preserve architectural side effects, condition codes, or exception behavior.

## Test/build signals
Mode: `compile`. Compiler options: `-O3 -march=z196 -mzarch`. Final checks: `scan-assembler-times "fiebr\t" 1`, `scan-assembler-times "fidbr\t" 1`, `scan-assembler-times "fixbr\t" 1`, `scan-assembler-times "fiebra\t" 4`, `scan-assembler-times "fidbra\t" 4`, `scan-assembler-times "fixbra\t" 4`. Assembler or dump expectations mention `fiebr\t`, `fidbr\t`, `fixbr\t`, `fiebra\t`, `fidbra\t`, `fixbra\t`.
