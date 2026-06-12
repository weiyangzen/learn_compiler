# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/convert-6.c

## Purpose
This file is a GCC DejaGNU `compile`-time RVV VLS test that checks scalar cast loops against RVV conversion and narrowing conversion instructions. It lives in the fixed-length autovectorization suite, so it instantiates the same source shape across many explicit vector sizes and then checks whether the RISC-V vector backend emits the intended instruction sequence under `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -mrvv-max-lmul=m8 -fno-trapping-math -fdump-tree-optimized`.

## Important APIs/Data Structures
`DEF_CONVERT`: Defines a noipa cast loop `dst[i] = (TYPE2) a[i]`, preventing interprocedural rewriting from hiding conversion behavior. Important scalar element types: int8_t, float, uint8_t, int16_t, double, uint16_t.

## Control Flow
The file expands 30 macro instantiations across fixed lengths 4, 16, 32, 64, 128, 256, 512, 1024. Each instantiation becomes a tiny single-loop kernel, so the control flow is intentionally trivial and dominated by the elementwise expression encoded by `DEF_CONVERT`.

## Dependencies
Direct source dependency: `def.h`, which supplies the vector typedefs and generator macros used by this file. Build/test harness dependency: GCC DejaGNU directives (`dg-do`, `dg-options`, `dg-final`) drive how the file is compiled and what artifacts are checked. Target dependency: `rv64gcv_zvfh_zvl4096b` enables RVV features required by the expected instructions. LMUL dependency: `m8` allows the suite to cover the largest fixed-length instances in this file. Math-mode dependency: `-fno-trapping-math` removes trapping concerns that would otherwise block some conversion rewrites. IR dependency: the optimized tree dump is produced so the test can forbid fallback scalarization patterns such as repeated tuple literals.

## Integration Points
The file integrates with the GCC vectorizer by presenting small canonical loops or vector expressions whose shape should be recognized by tree/RTL passes. It integrates with backend verification by scanning the final assembler for `vfwcvt\.f\.x\.v` exactly 30 time(s); `vsext\.vf2` exactly 15 time(s); `vzext\.vf2` exactly 15 time(s). It also guards against undesirable lowering artifacts: `csrr`. On the GIMPLE side it forbids patterns such as `1,1 in optimized dump`, `2,2 in optimized dump`, `4,4 in optimized dump`, `16,16 in optimized dump`, `32,32 in optimized dump`, `64,64 in optimized dump`, and 6 more, which helps catch partial scalarization or tuple construction regressions.

## Risks
This is a compile-only test, so it does not validate runtime numerical correctness, exception behavior, or ABI interactions after code generation. Assembler count checks are sensitive to backend canonicalization changes; a semantically equivalent instruction sequence can still fail the test if mnemonic shape changes. The tree-dump negative checks are tied to optimizer dump formatting as well as behavior, which can create maintenance churn when middle-end dumps evolve. The permissive math flags used here mean the coverage is intentionally narrower than strict IEEE compilation modes.

## Test/Build Signals
Compilation mode: `compile`. Build flags: `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -mrvv-max-lmul=m8 -fno-trapping-math -fdump-tree-optimized`. Assembler positives: `vfwcvt\.f\.x\.v` x30; `vsext\.vf2` x15; `vzext\.vf2` x15. Assembler negatives: `csrr`. Tree-dump negatives: `1,1 in optimized dump`, `2,2 in optimized dump`, `4,4 in optimized dump`, `16,16 in optimized dump`, `32,32 in optimized dump`, `64,64 in optimized dump`, `128,128 in optimized dump`, `256,256 in optimized dump`, `512,512 in optimized dump`, `1024,1024 in optimized dump`, `2048,2048 in optimized dump`, `4096,4096 in optimized dump`.
