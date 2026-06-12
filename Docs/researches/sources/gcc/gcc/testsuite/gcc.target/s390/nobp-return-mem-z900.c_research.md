# Research: sources/gcc/gcc/testsuite/gcc.target/s390/nobp-return-mem-z900.c

## Purpose
This file is a GCC testsuite runtime-and-scan testcase named `nobp-return-mem-z900.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. Its main purpose is to lock down S/390 no-branch-prediction thunk generation for indirect jumps, function pointers, or returns. The concrete callable surface in this file is `__attribute__`, `main`. Scenario-shaping options include `-O3 -march=z900 --save-temps -mfunction-return-mem=thunk -mindirect-branch-table`.

## Important APIs/data structures
Defined entry points include `__attribute__`, `main`. File-scope objects or declarations include `gl`. The builtin surface is `__builtin_abort`. GCC attributes participating in semantics include `noinline`, `noclone`.

## Control flow
The file usually drives one or more helper functions from `main`, then uses `assert`, `__builtin_abort`, or a returned status code to turn backend behavior into a runtime pass/fail result. Raw source flow markers include 2 `for` loop(s), 2 `if` condition(s), 3 `return` site(s). Named functions participating directly are `__attribute__`, `main`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `jg\t__s390_indirect_jump`, `jge\t__s390_indirect_jump`, `jgle\t__s390_indirect_jump`, `ex\t`, `section\t.s390_indirect_jump`, `section\t.s390_indirect_call`, `section\t.s390_return_reg`, `section\t.s390_return_mem`.

## Dependencies
DejaGNU drives it with mode `run`. Compiler-option dependencies include `-O3 -march=z900 --save-temps -mfunction-return-mem=thunk -mindirect-branch-table`. It also depends on GCC correctly parsing attributes such as `noinline`, `noclone`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `jg\t__s390_indirect_jump`, `jge\t__s390_indirect_jump`, `jgle\t__s390_indirect_jump`, `ex\t`, `section\t.s390_indirect_jump`, `section\t.s390_indirect_call`, `section\t.s390_return_reg`, `section\t.s390_return_mem`, which ties the test directly to S/390 lowering details. Builtins such as `__builtin_abort` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them. Attribute handling through `noinline`, `noclone` is part of the integration surface. The no-branch-prediction family also integrates with the out-of-line thunk sections that GCC emits on hardened indirect-branch or return paths.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. The thunk tests are risky to maintain because security-hardening changes can legitimately alter section layout or thunk naming while still preserving semantics.

## Test/build signals
Mode: `run`. Compiler options: `-O3 -march=z900 --save-temps -mfunction-return-mem=thunk -mindirect-branch-table`. Final checks: `scan-assembler-times "jg\t__s390_indirect_jump" 3`, `scan-assembler "jge\t__s390_indirect_jump"`, `scan-assembler "jgle\t__s390_indirect_jump"`, `scan-assembler "ex\t"`, `scan-assembler-not "section\t.s390_indirect_jump"`, `scan-assembler-not "section\t.s390_indirect_call"`, `scan-assembler-not "section\t.s390_return_reg"`, `scan-assembler "section\t.s390_return_mem"`. Assembler or dump expectations mention `jg\t__s390_indirect_jump`, `jge\t__s390_indirect_jump`, `jgle\t__s390_indirect_jump`, `ex\t`, `section\t.s390_indirect_jump`, `section\t.s390_indirect_call`, `section\t.s390_return_reg`, `section\t.s390_return_mem`.
