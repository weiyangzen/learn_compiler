# Research: sources/gcc/gcc/testsuite/gcc.target/s390/nobp-indirect-jump-inline-attr.c

## Purpose
This file is a GCC testsuite runtime-and-scan testcase named `nobp-indirect-jump-inline-attr.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as This is a copy of the gcc.c-torture/execute/20040302-1.c testcase. Its main purpose is to lock down S/390 no-branch-prediction thunk generation for indirect jumps, function pointers, or returns. The concrete callable surface in this file is `foo`, `__attribute__`, `main`. Scenario-shaping options include `-O3 -march=z10 --save-temps -mindirect-branch-table`.

## Important APIs/data structures
Defined entry points include `foo`, `__attribute__`, `main`. File-scope objects or declarations include `code`. GCC attributes participating in semantics include `indirect_branch_jump`, `thunk`, `inline`.

## Control flow
The file usually drives one or more helper functions from `main`, then uses `assert`, `__builtin_abort`, or a returned status code to turn backend behavior into a runtime pass/fail result. Raw source flow markers include 2 `return` site(s). Named functions participating directly are `foo`, `__attribute__`, `main`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `exrl`, `jg\t__s390_indirect_jump`, `section\t.s390_indirect_jump`, `section\t.s390_indirect_call`, `section\t.s390_return_reg`, `section\t.s390_return_mem`.

## Dependencies
DejaGNU drives it with mode `run`. Target gating depends on effective-target checks such as `label_values`. Compiler-option dependencies include `-O3 -march=z10 --save-temps -mindirect-branch-table`. It also depends on GCC correctly parsing attributes such as `indirect_branch_jump`, `thunk`, `inline`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `exrl`, `jg\t__s390_indirect_jump`, `section\t.s390_indirect_jump`, `section\t.s390_indirect_call`, `section\t.s390_return_reg`, `section\t.s390_return_mem`, which ties the test directly to S/390 lowering details. Attribute handling through `indirect_branch_jump`, `thunk`, `inline` is part of the integration surface. The no-branch-prediction family also integrates with the out-of-line thunk sections that GCC emits on hardened indirect-branch or return paths.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. The thunk tests are risky to maintain because security-hardening changes can legitimately alter section layout or thunk naming while still preserving semantics.

## Test/build signals
Mode: `run`. Target gates: `label_values`. Compiler options: `-O3 -march=z10 --save-temps -mindirect-branch-table`. Final checks: `scan-assembler-times "exrl" 1`, `scan-assembler-not "jg\t__s390_indirect_jump"`, `scan-assembler "section\t.s390_indirect_jump"`, `scan-assembler-not "section\t.s390_indirect_call"`, `scan-assembler-not "section\t.s390_return_reg"`, `scan-assembler-not "section\t.s390_return_mem"`. Assembler or dump expectations mention `exrl`, `jg\t__s390_indirect_jump`, `section\t.s390_indirect_jump`, `section\t.s390_indirect_call`, `section\t.s390_return_reg`, `section\t.s390_return_mem`.
