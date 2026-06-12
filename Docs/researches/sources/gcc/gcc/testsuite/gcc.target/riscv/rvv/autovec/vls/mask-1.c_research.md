# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/mask-1.c

## Purpose
This file checks logical AND on vector masks produced by fixed-length autovectorization. It is not validating integer data-path `vand`; it is validating mask-register lowering and verifying that optimized trees do not retain repeated constant shape artifacts.

## Important APIs/Data Structures
The file uses `DEF_MASK_LOGIC` from `def.h` with the operator `&`. It instantiates signed integer lane types from `int8_t` through `int64_t` across the usual width ladders, but the final assembly scan targets `vmand.mm`, which identifies mask-register operations rather than ordinary vector arithmetic.

## Control Flow
No direct control flow is written in the file. DejaGnu compiles with `-fdump-tree-optimized` and scheduler disabling, then scans for `vmand.mm` exactly 42 times, rejects `csrr`, and rejects a series of duplicated width markers such as `1,1`, `2,2`, and `4096,4096` in the optimized dump.

## Dependencies
The visible dependencies are `def.h`, DejaGnu compile and dump infrastructure, and the RVV backend under `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -fno-schedule-insns -fno-schedule-insns2 -mrvv-max-lmul=m8 -fdump-tree-optimized`. The tree-dump requirement makes the optimization pipeline itself part of the tested surface.

## Integration Points
This file integrates with predicate/mask production, boolean vector lowering, and tree-optimization cleanup before final RVV mask instruction selection. It therefore spans both middle-end canonicalization and backend `vmand.mm` emission.

## Risks
The test is doubly brittle because it relies on exact assembly shape and exact dump-text absence. Any tree-dump formatting change, width-printing change, or alternate but valid mask-lowering strategy could invalidate the assertions.

## Test/Build Signals
Passing signals are a successful compile, 42 `vmand.mm` matches, no `csrr`, and no forbidden duplicated width strings in the optimized tree dump.
