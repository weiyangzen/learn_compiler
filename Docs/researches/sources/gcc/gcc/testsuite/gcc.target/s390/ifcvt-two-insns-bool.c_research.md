# Research: sources/gcc/gcc/testsuite/gcc.target/s390/ifcvt-two-insns-bool.c

## Purpose
This file is a GCC testsuite runtime-and-scan testcase named `ifcvt-two-insns-bool.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Check if conversion for two instructions. Its main purpose is to lock down if-conversion on S/390, especially whether compare-and-select idioms collapse to one or two target instructions. The concrete callable surface in this file is `foo`, `main`. Scenario-shaping options include `-O2 -march=z13 -mzarch --save-temps`.

## Important APIs/data structures
Defined entry points include `foo`, `main`. GCC attributes participating in semantics include `noinline`. Included headers contributing declarations or target intrinsics are `<stdbool.h>`, `<limits.h>`, `<stdio.h>`, `<assert.h>`.

## Control flow
The file usually drives one or more helper functions from `main`, then uses `assert`, `__builtin_abort`, or a returned status code to turn backend behavior into a runtime pass/fail result. Raw source flow markers include 1 `for` loop(s), 2 `if` condition(s), 1 `return` site(s). Named functions participating directly are `foo`, `main`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `lochi(?:h|nle)\t%r.?,1`, `locr(?:h|nle)\t.*`.

## Dependencies
DejaGNU drives it with mode `run`. Compiler-option dependencies include `-O2 -march=z13 -mzarch --save-temps`. Source-level include dependencies are `<stdbool.h>`, `<limits.h>`, `<stdio.h>`, `<assert.h>`. It also depends on GCC correctly parsing attributes such as `noinline`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `lochi(?:h|nle)\t%r.?,1`, `locr(?:h|nle)\t.*`, which ties the test directly to S/390 lowering details. Attribute handling through `noinline` is part of the integration surface.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `run`. Compiler options: `-O2 -march=z13 -mzarch --save-temps`. Final checks: `scan-assembler "lochi(?:h|nle)\t%r.?,1"`, `scan-assembler "locr(?:h|nle)\t.*"`. Assembler or dump expectations mention `lochi(?:h|nle)\t%r.?,1`, `locr(?:h|nle)\t.*`.
