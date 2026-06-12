# Research: sources/gcc/gcc/testsuite/gcc.target/s390/morestack.c

## Purpose
This file is a GCC testsuite runtime testcase named `morestack.c` under `sources/gcc/gcc/testsuite/gcc.target/s390`. Its DejaGNU directives make the compiled artifact or runtime result the observable contract. The source comment frames it as Checks proper behavior of __morestack function - specifically, GPR values surviving, stack parameters being copied, and vararg pointer being correct. Its main purpose is to lock down split-stack or morestack handoff sequences in large-frame code. The concrete callable surface in this file is `testerr`, `main`. Scenario-shaping options include `-O2 -fsplit-stack`.

## Important APIs/data structures
Defined entry points include `testerr`, `main`. File-scope objects or declarations include `orig_r15`, `testparams`. Included headers contributing declarations or target intrinsics are `<stdlib.h>`.

## Control flow
The file usually drives one or more helper functions from `main`, then uses `assert`, `__builtin_abort`, or a returned status code to turn backend behavior into a runtime pass/fail result. Raw source flow markers include 1 `return` site(s). Named functions participating directly are `testerr`, `main`.

## Dependencies
DejaGNU drives it with mode `run`. Compiler-option dependencies include `-O2 -fsplit-stack`. Source-level include dependencies are `<stdlib.h>`.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface.

## Risks
Another risk is architecture drift: many expectations are valid only for the specific `-march`, ABI, or optimization level embedded in the file. These cases also guard target-specific expansions that are easy to perturb when generic middle-end optimization or RTL splitting changes the surrounding shape.

## Test/build signals
Mode: `run`. Compiler options: `-O2 -fsplit-stack`.
