# Research: sources/gcc/gcc/testsuite/gcc.target/s390/nobp-return-reg-mixed.c

## Purpose
This file is a GCC testsuite runtime-and-scan testcase named `nobp-return-reg-mixed.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as We have to generate different thunks for indirect branches depending on whether the code is compiled for pre z10 machines or later. This testcase makes sure this works within the same compile unit. Its main purpose is to lock down S/390 no-branch-prediction thunk generation for indirect jumps, function pointers, or returns. The concrete callable surface in this file is `__attribute__`, `main`. Scenario-shaping options include `-O3 -march=z900 --save-temps -mfunction-return-reg=thunk -mindirect-branch-table`.

## Important APIs/data structures
Defined entry points include `__attribute__`, `main`. The builtin surface is `__builtin_abort`. GCC attributes participating in semantics include `noinline`, `noclone`, `target`, `arch`, `z10`, `z9`, `ec`.

## Control flow
The file usually drives one or more helper functions from `main`, then uses `assert`, `__builtin_abort`, or a returned status code to turn backend behavior into a runtime pass/fail result. Raw source flow markers include 2 `if` condition(s), 3 `return` site(s). Named functions participating directly are `__attribute__`, `main`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `jg\t__s390_indirect_jump`, `jg\t__s390_indirect_jump_r1use`, `ex\t`, `exrl\t`, `section\t.s390_indirect_jump`, `section\t.s390_indirect_call`, `section\t.s390_return_reg`, `section\t.s390_return_mem`.

## Dependencies
DejaGNU drives it with mode `run`. Compiler-option dependencies include `-O3 -march=z900 --save-temps -mfunction-return-reg=thunk -mindirect-branch-table`. It also depends on GCC correctly parsing attributes such as `noinline`, `noclone`, `target`, `arch`, `z10`, `z9`, `ec`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `jg\t__s390_indirect_jump`, `jg\t__s390_indirect_jump_r1use`, `ex\t`, `exrl\t`, `section\t.s390_indirect_jump`, `section\t.s390_indirect_call`, `section\t.s390_return_reg`, `section\t.s390_return_mem`, which ties the test directly to S/390 lowering details. Builtins such as `__builtin_abort` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them. Attribute handling through `noinline`, `noclone`, `target`, `arch`, `z10`, `z9`, `ec` is part of the integration surface. The no-branch-prediction family also integrates with the out-of-line thunk sections that GCC emits on hardened indirect-branch or return paths.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. The thunk tests are risky to maintain because security-hardening changes can legitimately alter section layout or thunk naming while still preserving semantics.

## Test/build signals
Mode: `run`. Compiler options: `-O3 -march=z900 --save-temps -mfunction-return-reg=thunk -mindirect-branch-table`. Final checks: `scan-assembler-times "jg\t__s390_indirect_jump" 2`, `scan-assembler-times "jg\t__s390_indirect_jump_r1use" 1`, `scan-assembler-times "ex\t" 1`, `scan-assembler-times "exrl\t" 1`, `scan-assembler-not "section\t.s390_indirect_jump"`, `scan-assembler-not "section\t.s390_indirect_call"`, `scan-assembler "section\t.s390_return_reg"`, `scan-assembler-not "section\t.s390_return_mem"`. Assembler or dump expectations mention `jg\t__s390_indirect_jump`, `jg\t__s390_indirect_jump_r1use`, `ex\t`, `exrl\t`, `section\t.s390_indirect_jump`, `section\t.s390_indirect_call`, `section\t.s390_return_reg`, `section\t.s390_return_mem`.
