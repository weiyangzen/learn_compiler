# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/popcount.c

## Purpose
Exercises RVV autovectorization of scalar bit-manipulation builtins across a very wide destination/source type matrix. The file is both a correctness test and a stress test for vectorization coverage because it instantiates popcount, ctz, and ffs variants for signed and unsigned 8/16/32/64-bit inputs and outputs.

## Important APIs/Data Structures
Core generators are the macro families `DEF64`, `DEF32`, `DEFCTZ64`, `DEFCTZ32`, `DEFFFS64`, `DEFFFS32`, `TEST64`, `TEST32`, `TESTCTZ64`, `TESTCTZ32`, `TESTFFS64`, `TESTFFS32`. The implementation APIs under test are `__builtin_popcountll`, `__builtin_popcount`, `__builtin_ctzll`, `__builtin_ctz`, `__builtin_ffsll`, `__builtin_ffs`. Data is carried through stack arrays sized by `SZ=512`.

## Control Flow
Macro expansion first emits hundreds of tiny noipa worker functions that apply one builtin inside a simple counted loop. A second macro layer emits optimize("0") test wrappers that seed positive or negative input arrays, invoke the worker, and assert lane-by-lane equality against the same scalar builtin. The ctz wrappers explicitly skip zero inputs before validating, which matches builtin preconditions.

## Dependencies
Headers/includes: `stdint-gcc.h`, `assert.h`.

## Integration Points
This file is self-contained apart from `stdint-gcc.h` and `assert.h`. It integrates with the RISC-V testsuite through a run directive gated on `riscv_v` plus vectorizer dump flags such as `-fdump-tree-vect-details` and `-fno-vect-cost-model`.

## Risks
The sheer macro volume makes the test brittle to naming or builtin-signature changes. It also intentionally relies on builtin semantics for negative values and on avoiding zero for ctz validation; changing the source initialization pattern could introduce undefined-behavior noise instead of RVV regressions.

## Test/Build Signals
Test mode is `unspecified`. Scan/build signals: scan-tree-dump-times "LOOP VECTORIZED" 229 "vect" { target { { rv64 } && { ! riscv_zbb } } }; scan-tree-dump-times "LOOP VECTORIZED" 250 "vect" { target { { rv32 } || { riscv_zbb } } }
