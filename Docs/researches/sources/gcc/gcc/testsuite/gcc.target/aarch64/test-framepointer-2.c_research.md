# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/test-framepointer-2.c

## Purpose
This file is an AArch64 backend test for `test-framepointer-2` in the GCC testsuite. It captures a specific code-generation, ABI, or runtime contract that the AArch64 port must continue to satisfy.

## Important APIs/Data Structures
Headers/helper units: `"asm-adder-no-clobber-lr.c"`

## Control Flow
This is a runtime test: `main` or a small helper sequence constructs inputs, invokes the code under test, and aborts if lane values or scalar results do not match the expected behavior. Any surrounding target predicates in `dg-do run` gate execution to hardware or simulator configurations that can actually execute the generated code.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `"asm-adder-no-clobber-lr.c"`.

## Integration Points
The file pulls in companion `.c` fragments directly, which means it participates in a multi-file logical test while still compiling as a single translation unit. Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression. Runtime cases are sensitive to target availability and can fail for environment reasons such as missing hardware support, simulator differences, or ABI mismatches rather than a true compiler bug. Direct inclusion of another `.c` file increases coupling: changing helper definitions or type aliases in the companion unit can silently shift the meaning of this test.

## Test/Build Signals
Harness directives: `dg-do run`; `dg-options "-O2 -fomit-frame-pointer -mno-omit-leaf-frame-pointer -fno-inline --save-temps"`; `dg-final { scan-assembler-not "stp\tx29, x30, \\\[sp, -\[0-9\]+\\\]!" }`. Inline comments further document expected behavior, for example: `omit-frame-pointer is TRUE.` | `omit-leaf-frame-pointer is false, but irrelevant due to omit-frame-pointer.` | `LR is not being clobbered in the leaf.`.
