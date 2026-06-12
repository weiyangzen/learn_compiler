# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/avg-6.c

## Purpose
This compile-only VLS autovec test checks ceiling average recognition for int16_t/int32_t and uint16_t/uint32_t vector pairs.

## Important APIs/Data Structures
- The file includes `def.h` and instantiates the matrix with `DEF_AVG_CEIL `.
- Signed and unsigned lanes are tested side by side so GCC must choose both `vaadd` and `vaaddu` forms correctly.
- Vector lengths scale upward until the element width reaches the `zvl4096b` budget for this subset.

## Control Flow
The expected vector instructions are `vaadd.vv` and `vaaddu.vv`, with `vxrm` programmed to ceiling rounding mode via `csrwi vxrm, 0`. Compared with `avg-5.c`, this file stops at length 512 instead of 1024.

## Dependencies
- Includes "def.h".
- Requires RVV with `-fdump-tree-optimized` so the test can reject suspicious scalar tuple artifacts in optimized GIMPLE.
- Depends on `-mrvv-max-lmul=m8` and a large vector-length budget.

## Integration Points
These files check that GCC recognizes average idioms and maps them onto RVV rounding-aware average instructions instead of expanding manual add/shift sequences.

## Risks
- The test validates chosen rounding mode programming and instruction family, not every arithmetic corner case.
- `avg-6.c` closely resembles `avg-5.c`, so it carries some copy-paste-risk smell even though the shorter length envelope may be intentional coverage trimming.
- Macro-generated functions hide the explicit source loops from this file.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -mrvv-max-lmul=m8 -fdump-tree-optimized" } */`
- `/* { dg-final { scan-assembler-times {csrwi\s*vxrm,\s*0} 16 } } */`
- `/* { dg-final { scan-assembler-times {vaaddu\.vv} 8 } } */`
- `/* { dg-final { scan-assembler-times {vaadd\.vv} 8 } } */`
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
