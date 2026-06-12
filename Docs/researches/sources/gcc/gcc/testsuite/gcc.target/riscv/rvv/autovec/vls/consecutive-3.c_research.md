# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/consecutive-3.c

## Purpose
This file is a GCC DejaGNU `compile`-time RVV VLS test that checks whether fixed shuffle masks collapse to immediate `vrgather` forms when legal. It lives in the fixed-length autovectorization suite, so it instantiates the same source shape across many explicit vector sizes and then checks whether the RISC-V vector backend emits the intended instruction sequence under `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -fdump-tree-optimized`.

## Important APIs/Data Structures
`DEF_CONSECUTIVE`: Defines a wrapper over `__builtin_shufflevector` using compile-time `MASK_*` sequences. Important vector data structures: v8qi, v16qi, v32qi, v64qi, v128qi, v256qi, v512qi, v1024qi, and 39 more. Compile-time shuffle masks are declared locally: MASK_8, MASK_16, MASK_32, MASK_64, MASK_128, MASK_256, and 4 more. `__builtin_shufflevector` is the core API under test; the optimizer should map specific masks to `vrgather.vi` where profitable.

## Control Flow
The file expands 47 macro instantiations across fixed lengths 8..4096 (10 fixed lengths). Each instantiation becomes a tiny single-loop kernel, so the control flow is intentionally trivial and dominated by the elementwise expression encoded by `DEF_CONSECUTIVE`. The only executable statement is a vector shuffle expression, so instruction choice is driven entirely by mask shape rather than arithmetic legality. Its mask starts at lane 2 and explicitly forbids the `vrgather.vi ..., 1` form, so this is a negative/shape-sensitive shuffle test.

## Dependencies
Direct source dependency: `def.h`, which supplies the vector typedefs and generator macros used by this file. Build/test harness dependency: GCC DejaGNU directives (`dg-do`, `dg-options`, `dg-final`) drive how the file is compiled and what artifacts are checked. Target dependency: `rv64gcv_zvfh_zvl4096b` enables RVV features required by the expected instructions. IR dependency: the optimized tree dump is produced so the test can forbid fallback scalarization patterns such as repeated tuple literals.

## Integration Points
The file integrates with the GCC vectorizer by presenting small canonical loops or vector expressions whose shape should be recognized by tree/RTL passes. It also guards against undesirable lowering artifacts: `vrgather\.vi\s+v[0-9]+,\s*v[0-9]+,\s*1`.

## Risks
This is a compile-only test, so it does not validate runtime numerical correctness, exception behavior, or ABI interactions after code generation. This negative shuffle case is especially brittle because it depends on the optimizer not collapsing the mask to one particular immediate gather form.

## Test/Build Signals
Compilation mode: `compile`. Build flags: `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -fdump-tree-optimized`. Assembler negatives: `vrgather\.vi\s+v[0-9]+,\s*v[0-9]+,\s*1`.
