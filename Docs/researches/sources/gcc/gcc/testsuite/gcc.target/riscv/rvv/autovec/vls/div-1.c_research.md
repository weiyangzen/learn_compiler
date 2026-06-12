# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/div-1.c

## Purpose
This file is a GCC DejaGNU `compile`-time RVV VLS test that checks integer or floating division vectorization depending on the source family. It lives in the fixed-length autovectorization suite, so it instantiates the same source shape across many explicit vector sizes and then checks whether the RISC-V vector backend emits the intended instruction sequence under `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -fno-schedule-insns -fno-schedule-insns2 -mrvv-max-lmul=m8`.

## Important APIs/Data Structures
`DEF_OP_VV`: Defines a noinline loop that applies a vector-vector scalar operation `a[i] = b[i] OP c[i]` over `NUM` elements. Important scalar element types: int8_t, int16_t, int32_t, int64_t.

## Control Flow
The file expands 46 macro instantiations across fixed lengths 1..4096 (13 fixed lengths). Each instantiation becomes a tiny single-loop kernel, so the control flow is intentionally trivial and dominated by the elementwise expression encoded by `DEF_OP_VV`. The regex `vdivu?` makes the same file accept signed `vdiv.vv` and unsigned `vdivu.vv` depending on element type.

## Dependencies
Direct source dependency: `def.h`, which supplies the vector typedefs and generator macros used by this file. Build/test harness dependency: GCC DejaGNU directives (`dg-do`, `dg-options`, `dg-final`) drive how the file is compiled and what artifacts are checked. Target dependency: `rv64gcv_zvfh_zvl4096b` enables RVV features required by the expected instructions. LMUL dependency: `m8` allows the suite to cover the largest fixed-length instances in this file.

## Integration Points
The file integrates with the GCC vectorizer by presenting small canonical loops or vector expressions whose shape should be recognized by tree/RTL passes. It integrates with backend verification by scanning the final assembler for `vdivu?\.vv\s+v[0-9]+,\s*v[0-9]+,\s*v[0-9]+` exactly 44 time(s). It also guards against undesirable lowering artifacts: `csrr`.

## Risks
This is a compile-only test, so it does not validate runtime numerical correctness, exception behavior, or ABI interactions after code generation. Assembler count checks are sensitive to backend canonicalization changes; a semantically equivalent instruction sequence can still fail the test if mnemonic shape changes.

## Test/Build Signals
Compilation mode: `compile`. Build flags: `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -fno-schedule-insns -fno-schedule-insns2 -mrvv-max-lmul=m8`. Assembler positives: `vdivu?\.vv\s+v[0-9]+,\s*v[0-9]+,\s*v[0-9]+` x44. Assembler negatives: `csrr`.
