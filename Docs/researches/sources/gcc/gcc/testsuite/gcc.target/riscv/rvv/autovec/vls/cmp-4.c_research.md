# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/cmp-4.c

## Purpose
This compile-only VLS autovec test verifies elementwise greater-than-or-equal comparison lowering across integer and floating-point vector families.

## Important APIs/Data Structures
- The file includes `def.h` and relies on `DEF_OP_VV` to instantiate the full matrix.
- Coverage spans signed integers (`int8_t` through `int64_t`) plus `_Float16`, `float`, and `double` vectors.
- The expected RVV compare instructions are `vmsge.vv` for integer lanes and `vmfge.vv` for floating-point lanes.

## Control Flow
Macro expansion generates one function per type/length pair. GCC should vectorize the elementwise comparison and materialize a mask result using the relation-specific RVV compare instructions, without scalar CSR traffic or suspicious tuple leftovers in the optimized dump.

## Dependencies
- Includes "def.h".
- Requires RVV with `zvfh`, unscheduled assembly, and optimized-tree dumps.
- Uses the `zvl4096b` envelope to cover a broad fixed-length range.

## Integration Points
These files are primitive comparison regressions in the RVV VLS suite. They ensure the autovectorizer continues to map common relational operators onto the correct mask-producing instructions.

## Risks
- No runtime oracle is present, so NaN handling or corner-case signedness issues are only indirectly covered through code shape.
- Instruction-count expectations are backend-specific and may need updates after legal refactors.
- The relation semantics live behind `def.h` macro expansion rather than explicit local loops.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -fno-schedule-insns -fno-schedule-insns2 -mrvv-max-lmul=m8 -fdump-tree-optimized" } */`
- `/* { dg-final { scan-assembler-times {vmsge\.vv} 40 } } */`
- `/* { dg-final { scan-assembler-times {vmfge\.vv} 27 } } */`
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
