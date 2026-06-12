# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/builtin/rawmemchr-1.c

## Purpose
This is a runtime validation for rawmemchr builtin expansion in the GCC RISC-V RVV autovectorizer testsuite. It builds concrete inputs, executes the generated kernel(s), and checks that vectorized execution matches the scalar reference behavior expected by the test.

## Important APIs/Data Structures
Macros: rawmemchrT, runT. Named functions/entry points present in this file: main. Primary scalar types covered: int8_t, uint8_t, int16_t, uint16_t, int32_t, uint32_t, unsigned char, int.

## Control Flow
The file relies on macro expansion through rawmemchrT, runT to stamp out related kernels or harness fragments. Most executable structure is implicit, either because the file is mostly directives or because included templates provide the loop bodies. A `main` function drives the test by preparing buffers, invoking the generated routines, and aborting or asserting on the first semantic mismatch.

## Dependencies
Includes: string.h, assert.h, stdint.h, stdlib.h. Relevant DejaGnu options: { dg-additional-options "-std=gnu99 -O2 -ftree-loop-distribution -fdump-tree-ldist-details" }

## Integration Points
It integrates with DejaGnu runtime execution on `riscv_v` or narrower extension predicates from the file header, so failures can come from either code generation or execution semantics.

## Risks
The test is coupled to a specific optimization shape, so backend cleanup or naming changes can break it even when user-visible semantics remain correct. Builtin tests depend on front-end recognition and inlining flags in addition to RVV lowering, so option drift can move the code onto a different implementation path.

## Test/Build Signals
DejaGnu directives: { dg-do run { target { riscv_v } } }; { dg-additional-options "-std=gnu99 -O2 -ftree-loop-distribution -fdump-tree-ldist-details" }; { dg-final { scan-tree-dump-times "generated rawmemchrQI" 2 "ldist" } }; { dg-final { scan-tree-dump-times "generated rawmemchrHI" 2 "ldist" } } Key build/test checks: { dg-additional-options "-std=gnu99 -O2 -ftree-loop-distribution -fdump-tree-ldist-details" } | { dg-final { scan-tree-dump-times "generated rawmemchrQI" 2 "ldist" } } | { dg-final { scan-tree-dump-times "generated rawmemchrHI" 2 "ldist" } } | { dg-final { scan-tree-dump-times "generated rawmemchrSI" 2 "ldist" } }
