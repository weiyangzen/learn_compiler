# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/bswap16-0.c

## Purpose
This compile-only VLS autovec test verifies that `__builtin_bswap16` over `uint16_t` vectors is recognized and lowered into a pure vector shift/or sequence.

## Important APIs/Data Structures
- The file includes `def.h` and uses `DEF_OP_V` to instantiate many `uint16_t` vector lengths.
- The builtin under test is `__builtin_bswap16`.
- Coverage spans lane counts 1 through 2048, constrained by the `zvl4096b` byte budget.

## Control Flow
Each generated function applies byte-swap to every `uint16_t` lane. The backend is expected to emit right-shift-by-8, left-shift-by-8, and bitwise-or vector instructions rather than scalar byte manipulation.

## Dependencies
- Includes "def.h".
- Requires optimized-tree dumps and RVV code generation for large fixed-length vectors.
- Uses `-ffast-math`, although the semantic core here is integer-only.

## Integration Points
This file is a pattern-recognition regression for byte-swap idioms in the RVV VLS suite, proving that the autovectorizer can assemble the transformation from primitive vector shifts and ors.

## Risks
- No runtime oracle exists here; only the chosen code shape is checked.
- The test is sensitive to any future backend that introduces a different but equivalent byte-swap lowering sequence.
- The actual loop bodies are hidden behind `def.h` macros.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -mrvv-max-lmul=m8 -ffast-math -fdump-tree-optimized" } */`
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
- `/* { dg-final { scan-assembler-times {vsrl\.vi\s+v[0-9]+,\s*v[0-9]+,\s*8} 11 } } */`
- `/* { dg-final { scan-assembler-times {vsll\.vi\s+v[0-9]+,\s*v[0-9]+,\s*8} 11 } } */`
- `/* { dg-final { scan-assembler-times {vor\.vv\s+v[0-9]+,\s*v[0-9]+,\s*v[0-9]+} 11 } } */`
