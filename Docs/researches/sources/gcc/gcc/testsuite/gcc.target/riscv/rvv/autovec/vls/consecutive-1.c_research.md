# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/consecutive-1.c

## Purpose
This file is a GCC DejaGNU `compile`-time RVV VLS test that checks whether fixed shuffle masks collapse to immediate `vrgather` forms when legal. It lives in the fixed-length autovectorization suite, so it instantiates the same source shape across many explicit vector sizes and then checks whether the RISC-V vector backend emits the intended instruction sequence under `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -mrvv-max-lmul=m8 -O3 -fdump-tree-optimized`.

## Important APIs/Data Structures
`DEF_CONSECUTIVE`: Defines a wrapper over `__builtin_shufflevector` using compile-time `MASK_*` sequences. Important vector data structures: v8qi, v16qi, v32qi, v64qi, v128qi, v256qi, v512qi, v1024qi, and 63 more. Compile-time shuffle masks are declared locally: MASK_8, MASK_16, MASK_32, MASK_64, MASK_128, MASK_256, and 4 more. `__builtin_shufflevector` is the core API under test; the optimizer should map specific masks to `vrgather.vi` where profitable.

## Control Flow
The file expands 71 macro instantiations across fixed lengths 8..4096 (10 fixed lengths). Each instantiation becomes a tiny single-loop kernel, so the control flow is intentionally trivial and dominated by the elementwise expression encoded by `DEF_CONSECUTIVE`. The only executable statement is a vector shuffle expression, so instruction choice is driven entirely by mask shape rather than arithmetic legality. Its mask alternates `0,1` patterns and expects many `vrgather.vi ..., 0` matches, so the optimizer should collapse the shuffle to an immediate gather of the first consecutive pair.

## Dependencies
Direct source dependency: `def.h`, which supplies the vector typedefs and generator macros used by this file. Build/test harness dependency: GCC DejaGNU directives (`dg-do`, `dg-options`, `dg-final`) drive how the file is compiled and what artifacts are checked. Target dependency: `rv64gcv_zvfh_zvl4096b` enables RVV features required by the expected instructions. LMUL dependency: `m8` allows the suite to cover the largest fixed-length instances in this file. IR dependency: the optimized tree dump is produced so the test can forbid fallback scalarization patterns such as repeated tuple literals.

## Integration Points
The file integrates with the GCC vectorizer by presenting small canonical loops or vector expressions whose shape should be recognized by tree/RTL passes. It integrates with backend verification by scanning the final assembler for `vrgather\.vi\s+v[0-9]+,\s*v[0-9]+,\s*0` exactly 71 time(s).

## Risks
This is a compile-only test, so it does not validate runtime numerical correctness, exception behavior, or ABI interactions after code generation. Assembler count checks are sensitive to backend canonicalization changes; a semantically equivalent instruction sequence can still fail the test if mnemonic shape changes.

## Test/Build Signals
Compilation mode: `compile`. Build flags: `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -mrvv-max-lmul=m8 -O3 -fdump-tree-optimized`. Assembler positives: `vrgather\.vi\s+v[0-9]+,\s*v[0-9]+,\s*0` x71.
