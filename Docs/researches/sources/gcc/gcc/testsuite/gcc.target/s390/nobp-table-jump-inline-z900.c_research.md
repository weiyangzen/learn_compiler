# Research: sources/gcc/gcc/testsuite/gcc.target/s390/nobp-table-jump-inline-z900.c

## Purpose
This file is a GCC testsuite runtime-and-scan testcase named `nobp-table-jump-inline-z900.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as case-values-threshold will be set to 20 by the back-end when jump thunk are requested. Its main purpose is to lock down S/390 no-branch-prediction thunk generation for indirect jumps, function pointers, or returns. The concrete callable surface in this file is `__attribute__`, `main`. Scenario-shaping options include `-O3 -march=z900 -mzarch --save-temps -mindirect-branch-jump=thunk-inline -mindirect-branch-table`.

## Important APIs/data structures
Defined entry points include `__attribute__`, `main`. The builtin surface is `__builtin_abort`. GCC attributes participating in semantics include `noipa`.

## Control flow
The file usually drives one or more helper functions from `main`, then uses `assert`, `__builtin_abort`, or a returned status code to turn backend behavior into a runtime pass/fail result. Raw source flow markers include 1 `if` condition(s), 1 `switch` statement(s), 20 `case` label(s), 22 `return` site(s). Named functions participating directly are `__attribute__`, `main`. After compilation, DejaGNU finishes the control-flow contract by scanning for artifacts such as `\tex\t`, `section\t.s390_indirect_jump`, `section\t.s390_indirect_call`, `section\t.s390_return_fromreg`, `section\t.s390_return_frommem`.

## Dependencies
DejaGNU drives it with mode `run`. Compiler-option dependencies include `-O3 -march=z900 -mzarch --save-temps -mindirect-branch-jump=thunk-inline -mindirect-branch-table`. It also depends on GCC correctly parsing attributes such as `noipa`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Its strongest backend integration point is artifact scanning for `\tex\t`, `section\t.s390_indirect_jump`, `section\t.s390_indirect_call`, `section\t.s390_return_fromreg`, `section\t.s390_return_frommem`, which ties the test directly to S/390 lowering details. Builtins such as `__builtin_abort` connect the source directly to front-end builtin expansion and the S/390 backend patterns that lower them. Attribute handling through `noipa` is part of the integration surface. The no-branch-prediction family also integrates with the out-of-line thunk sections that GCC emits on hardened indirect-branch or return paths.

## Risks
The biggest regression risk is brittleness in exact scan strings: legitimate backend cleanups can still break the test if they rename, reorder, or slightly reformatted the expected instructions. Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. The thunk tests are risky to maintain because security-hardening changes can legitimately alter section layout or thunk naming while still preserving semantics.

## Test/build signals
Mode: `run`. Compiler options: `-O3 -march=z900 -mzarch --save-temps -mindirect-branch-jump=thunk-inline -mindirect-branch-table`. Final checks: `scan-assembler-times "\tex\t" 1`, `scan-assembler "section\t.s390_indirect_jump"`, `scan-assembler-not "section\t.s390_indirect_call"`, `scan-assembler-not "section\t.s390_return_fromreg"`, `scan-assembler-not "section\t.s390_return_frommem"`. Assembler or dump expectations mention `\tex\t`, `section\t.s390_indirect_jump`, `section\t.s390_indirect_call`, `section\t.s390_return_fromreg`, `section\t.s390_return_frommem`.
