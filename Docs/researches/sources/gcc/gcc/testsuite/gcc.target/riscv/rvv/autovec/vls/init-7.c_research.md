# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/init-7.c

## Purpose
This test checks fixed-length vector initialization for `double` vectors under RVV. Unlike the integer variant beside it, this case validates that literal floating-point sequences are loaded in a stable way rather than synthesized with `vid.v`.

## Important APIs/Data Structures
The file uses `DEF_INIT` from `def.h` to instantiate `v2df`, `v4df`, `v8df`, `v16df`, `v32df`, `v64df`, and `v128df`. Each macro call supplies the ordered constant sequence `0..N-1`, expressed as `double` elements.

## Control Flow
There is no explicit function logic in the source body. The effective test flow is macro expansion, compilation under RVV options, and a `dg-final` assembler scan that requires `vle64.v` seven times.

## Dependencies
The file depends on `def.h`, DejaGnu compile directives, and the target tuple implied by `-march=rv64gcv_zvfh_zvl1024b -mabi=lp64d -O3 -mrvv-max-lmul=m8`. Because only listed files may be used, the exact macro expansion is not inspected.

## Integration Points
This case integrates with GCC's floating-point constant materialization for fixed-length RVV vectors. The `vle64.v` scan links vector literal lowering to load-based backend code generation for 64-bit floating-point lanes.

## Risks
The scan assumes a load-oriented lowering strategy and exact instruction count. If the compiler starts folding small constants differently, sharing constant pools, or using alternate move sequences, the test can fail without a user-visible semantic regression.

## Test/Build Signals
The test is compile-only and passes when GCC emits seven `vle64.v` instructions and accepts the RV64 double-precision vector configuration. The absence of any additional tree-dump checks means the primary signal is backend assembly shape.
