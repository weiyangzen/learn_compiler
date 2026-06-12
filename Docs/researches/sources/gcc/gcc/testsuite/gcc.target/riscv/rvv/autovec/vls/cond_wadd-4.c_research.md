# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/cond_wadd-4.c

## Purpose
This file is a GCC DejaGNU `compile`-time RVV VLS test that checks masked widening add recognition for floating widening-add forms. It lives in the fixed-length autovectorization suite, so it instantiates the same source shape across many explicit vector sizes and then checks whether the RISC-V vector backend emits the intended instruction sequence under `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -mrvv-max-lmul=m8 -ffast-math -fdump-tree-optimized`.

## Important APIs/Data Structures
`DEF_COND_OP_WWV`: Defines a masked widening loop where the left operand is already widened and the right operand is narrow. Important scalar element types: float, double.

## Control Flow
The file expands 17 macro instantiations across fixed lengths 4..1024 (9 fixed lengths). Each instantiation becomes a tiny single-loop kernel, so the control flow is intentionally trivial and dominated by the elementwise expression encoded by `DEF_COND_OP_WWV`. The expected instruction is masked `vfwadd.wv`, so the test is specifically about wide destination plus narrow addend behavior under a boolean mask.

## Dependencies
Direct source dependency: `def.h`, which supplies the vector typedefs and generator macros used by this file. Build/test harness dependency: GCC DejaGNU directives (`dg-do`, `dg-options`, `dg-final`) drive how the file is compiled and what artifacts are checked. Target dependency: `rv64gcv_zvfh_zvl4096b` enables RVV features required by the expected instructions. LMUL dependency: `m8` allows the suite to cover the largest fixed-length instances in this file. Math-mode dependency: `-ffast-math` relaxes IEEE constraints so compare-select or fused forms can collapse to RVV FP min/max/FMA instructions. IR dependency: the optimized tree dump is produced so the test can forbid fallback scalarization patterns such as repeated tuple literals.

## Integration Points
The file integrates with the GCC vectorizer by presenting small canonical loops or vector expressions whose shape should be recognized by tree/RTL passes. It integrates with backend verification by scanning the final assembler for `vfwadd\.wv\s+v[0-9]+,\s*v[0-9]+,\s*v[0-9]+,\s*v0.t` exactly 17 time(s). It also guards against undesirable lowering artifacts: `csrr`, `vmerge`. On the GIMPLE side it forbids patterns such as `1,1 in optimized dump`, `2,2 in optimized dump`, `4,4 in optimized dump`, `16,16 in optimized dump`, `32,32 in optimized dump`, `64,64 in optimized dump`, and 6 more, which helps catch partial scalarization or tuple construction regressions.

## Risks
This is a compile-only test, so it does not validate runtime numerical correctness, exception behavior, or ABI interactions after code generation. Assembler count checks are sensitive to backend canonicalization changes; a semantically equivalent instruction sequence can still fail the test if mnemonic shape changes. The tree-dump negative checks are tied to optimizer dump formatting as well as behavior, which can create maintenance churn when middle-end dumps evolve. The permissive math flags used here mean the coverage is intentionally narrower than strict IEEE compilation modes.

## Test/Build Signals
Compilation mode: `compile`. Build flags: `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -mrvv-max-lmul=m8 -ffast-math -fdump-tree-optimized`. Assembler positives: `vfwadd\.wv\s+v[0-9]+,\s*v[0-9]+,\s*v[0-9]+,\s*v0.t` x17. Assembler negatives: `csrr`, `vmerge`. Tree-dump negatives: `1,1 in optimized dump`, `2,2 in optimized dump`, `4,4 in optimized dump`, `16,16 in optimized dump`, `32,32 in optimized dump`, `64,64 in optimized dump`, `128,128 in optimized dump`, `256,256 in optimized dump`, `512,512 in optimized dump`, `1024,1024 in optimized dump`, `2048,2048 in optimized dump`, `4096,4096 in optimized dump`.
