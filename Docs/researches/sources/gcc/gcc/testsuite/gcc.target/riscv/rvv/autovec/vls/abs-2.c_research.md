# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/abs-2.c

## Purpose
This compile-only RVV autovec test verifies vectorized signed integer absolute value lowering across `int8_t`, `int16_t`, `int32_t`, and `int64_t` VLS vectors.

## Important APIs/Data Structures
- The file includes `def.h` and uses `DEF_OP_V` to instantiate the test matrix.
- The builtin under test is `__builtin_abs`, but the generated function family is named `neg` in the macro invocations.
- Coverage spans byte through doubleword integer vectors, with the longest lengths trimmed by element width.

## Control Flow
Each macro-generated function should compile into a vector absolute-value sequence. The final scans expect GCC to synthesize that behavior with `vrsub.vi` and `vmax.vv` rather than a scalar fallback.

## Dependencies
- Includes "def.h".
- Requires RVV with `zvl4096b` and optimized-tree dumps.
- Relies on DejaGnu to prove both assembly shape and absence of suspicious scalarized tuple markers in the optimized dump.

## Integration Points
This test complements the floating `fabs` coverage by checking the signed-integer lowering path used by GCC RVV autovectorization for absolute value.

## Risks
- The file proves the chosen code shape, not undefined-behavior corner cases such as `INT_MIN` saturation policy.
- Macro-generated bodies are opaque from this file alone.
- Instruction-count checks can drift if GCC learns a different but equivalent absolute-value lowering.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-march=rv64gcv_zvl4096b -mabi=lp64d -O3 -mrvv-max-lmul=m8 -fdump-tree-optimized" } */`
- `/* { dg-final { scan-assembler-times {vrsub\.vi} 38 } } */`
- `/* { dg-final { scan-assembler-times {vmax\.vv} 38 } } */`
- `/* { dg-final { scan-assembler-not {csrr} } } */`
- `/* { dg-final { scan-tree-dump-not "1,1" "optimized" } } */`
- `/* { dg-final { scan-tree-dump-not "2,2" "optimized" } } */`
- `/* { dg-final { scan-tree-dump-not "4,4" "optimized" } } */`
- `/* { dg-final { scan-tree-dump-not "16,16" "optimized" } } */`
- `/* { dg-final { scan-tree-dump-not "32,32" "optimized" } } */`
- `/* { dg-final { scan-tree-dump-not "64,64" "optimized" } } */`
- `/* { dg-final { scan-tree-dump-not "128,128" "optimized" } } */`
- `/* { dg-final { scan-tree-dump-not "256,256" "optimized" } } */`
- `/* { dg-final { scan-tree-dump-not "512,512" "optimized" } } */`
- `/* { dg-final { scan-tree-dump-not "1024,1024" "optimized" } } */`
- `/* { dg-final { scan-tree-dump-not "2048,2048" "optimized" } } */`
- `/* { dg-final { scan-tree-dump-not "4096,4096" "optimized" } } */`
