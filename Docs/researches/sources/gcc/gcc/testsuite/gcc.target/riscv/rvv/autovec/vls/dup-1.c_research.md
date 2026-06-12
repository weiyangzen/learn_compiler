# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/dup-1.c

## Purpose
This file is a GCC DejaGNU `compile`-time RVV VLS test that checks scalar duplication stores lower to vector splat plus one vector store. It lives in the fixed-length autovectorization suite, so it instantiates the same source shape across many explicit vector sizes and then checks whether the RISC-V vector backend emits the intended instruction sequence under `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -fno-builtin -fno-schedule-insns -fno-schedule-insns2 -mrvv-max-lmul=m8`.

## Important APIs/Data Structures
Handwritten `fooN` functions each implement a straight scalar fill loop `in[i] = x` for one fixed trip count. The primary API contract is DejaGNU `check-function-bodies`, which matches exact `vset[i]vli`, splat, store, and `ret` sequences in comments.

## Control Flow
The file is hand-written rather than macro-generated and defines 11 scalar fill loops with constant trip counts chosen to map onto different LMUL settings. There is no dynamic branching in the source; the test depends on the compiler replacing the scalar loop with one vector splat and one vector store.

## Dependencies
Direct source dependency: `def.h`, which supplies the vector typedefs and generator macros used by this file. Build/test harness dependency: GCC DejaGNU directives (`dg-do`, `dg-options`, `dg-final`) drive how the file is compiled and what artifacts are checked. Target dependency: `rv64gcv_zvfh_zvl4096b` enables RVV features required by the expected instructions. LMUL dependency: `m8` allows the suite to cover the largest fixed-length instances in this file. Pattern dependency: `check-function-bodies` consumes the regex comments in the file as exact assembly contracts.

## Integration Points
The file integrates with the GCC vectorizer by presenting small canonical loops or vector expressions whose shape should be recognized by tree/RTL passes. Instead of generic scan counts, the duplication test binds each function to a specific prologue/body/epilogue regex, making instruction selection and chosen LMUL part of the contract.

## Risks
This is a compile-only test, so it does not validate runtime numerical correctness, exception behavior, or ABI interactions after code generation. The `out` parameter is unused in the handwritten functions; that is fine for codegen coverage, but it underscores that these tests are about instruction shape rather than API realism.

## Test/Build Signals
Compilation mode: `compile`. Build flags: `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -fno-builtin -fno-schedule-insns -fno-schedule-insns2 -mrvv-max-lmul=m8`. Body matching: `check-function-bodies` enforces full-function regex contracts taken from the in-file comments.
