# Research: sources/gcc/gcc/testsuite/gcc.target/s390/mul-signed-overflow-1.c

## Purpose
This file is a GCC testsuite runtime-and-scan testcase named `mul-signed-overflow-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as z14 only because we need msrkc, msc, msgrkc, msgc. Its main purpose is to lock down wide multiply and signed-overflow instruction selection. The concrete callable surface in this file is `__attribute__`, `main`. Scenario-shaping options include `-O3 -march=z14 -mzarch --save-temps`.

## Important APIs/data structures
Defined entry points include `__attribute__`, `main`. The builtin surface is `__builtin_smul_overflow`, `__builtin_smull_overflow`, `__builtin_smulll_overflow`, `__builtin_abort`. GCC attributes participating in semantics include `noinline`, `noclone`. Included headers contributing declarations or target intrinsics are `<stddef.h>`, `<limits.h>`.

## Control flow
The file usually drives one or more helper functions from `main`, then uses `assert`, `__builtin_abort`, or a returned status code to turn backend behavior into a runtime pass/fail result. Raw source flow markers include 1 `if` condition(s), 4 `return` site(s). Named functions participating directly are `__attribute__`, `main`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `\tcr`, `\txr`, `\tnr`, `\tcgr`, `\txgr`, `\tngr`, `\trisbg`, `ci`, and 2 more.

## Dependencies
DejaGNU drives it with mode `compile`, `run target s390_z14_hw`. Compiler-option dependencies include `-O3 -march=z14 -mzarch --save-temps`. Source-level include dependencies are `<stddef.h>`, `<limits.h>`. It also depends on GCC correctly parsing attributes such as `noinline`, `noclone`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `\tcr`, `\txr`, `\tnr`, `\tcgr`, `\txgr`, `\tngr`, `\trisbg`, `ci`, and 2 more, which ties the test directly to S/390 lowering details. Builtins such as `__builtin_smul_overflow`, `__builtin_smull_overflow`, `__builtin_smulll_overflow`, `__builtin_abort` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them. Attribute handling through `noinline`, `noclone` is part of the integration surface.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file.

## Test/build signals
Mode: `compile`, `run target s390_z14_hw`. Compiler options: `-O3 -march=z14 -mzarch --save-temps`. Final checks: `scan-assembler-not "\tcr"`, `scan-assembler-not "\txr"`, `scan-assembler-not "\tnr"`, `scan-assembler-not "\tcgr"`, `scan-assembler-not "\txgr"`, `scan-assembler-not "\tngr"`, `scan-assembler-not "\trisbg" target lp64`, `scan-assembler-times "ci" 1`, and 2 more. Assembler or dump expectations mention `\tcr`, `\txr`, `\tnr`, `\tcgr`, `\txgr`, `\tngr`, `\trisbg`, `ci`, `\tlochio\t`, `\tlocghio\t`.
