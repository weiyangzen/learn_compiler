# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/init-3.c

## Purpose
This file is a GCC DejaGNU `compile`-time RVV VLS test that checks vector constant construction and literal lowering for fixed-length GNU vectors. It lives in the fixed-length autovectorization suite, so it instantiates the same source shape across many explicit vector sizes and then checks whether the RISC-V vector backend emits the intended instruction sequence under `-march=rv64gcv_zvfh_zvl256b -mabi=lp64d -O3 -mrvv-max-lmul=m8`.

## Important APIs/Data Structures
`DEF_INIT`: Defines a function that builds a GNU vector literal from scalar arguments and stores it to memory in one typed assignment. Important vector data structures: v2hf, v4hf, v8hf. Important scalar element types: _Float16.

## Control Flow
The file expands 3 macro instantiations across fixed lengths 0..8 (9 fixed lengths). Each instantiation becomes a tiny single-loop kernel, so the control flow is intentionally trivial and dominated by the elementwise expression encoded by `DEF_INIT`. Each function constructs a GNU vector literal from scalar arguments and stores it directly through a typed pointer; there is no explicit loop in source, so the backend chooses between synthetic index generation and constant-pool loads. FP16 initializers expect `vle16.v` loads, implying constant-pool materialization instead of synthesized indices.

## Dependencies
Direct source dependency: `def.h`, which supplies the vector typedefs and generator macros used by this file. Build/test harness dependency: GCC DejaGNU directives (`dg-do`, `dg-options`, `dg-final`) drive how the file is compiled and what artifacts are checked. Target dependency: `rv64gcv_zvfh_zvl256b` enables RVV features required by the expected instructions. LMUL dependency: `m8` allows the suite to cover the largest fixed-length instances in this file.

## Integration Points
The file integrates with the GCC vectorizer by presenting small canonical loops or vector expressions whose shape should be recognized by tree/RTL passes. It integrates with backend verification by scanning the final assembler for `vle16\.v` exactly 7 time(s).

## Risks
This is a compile-only test, so it does not validate runtime numerical correctness, exception behavior, or ABI interactions after code generation. Assembler count checks are sensitive to backend canonicalization changes; a semantically equivalent instruction sequence can still fail the test if mnemonic shape changes.

## Test/Build Signals
Compilation mode: `compile`. Build flags: `-march=rv64gcv_zvfh_zvl256b -mabi=lp64d -O3 -mrvv-max-lmul=m8`. Assembler positives: `vle16\.v` x7.
