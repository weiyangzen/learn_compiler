# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/combine-merge-1.c

## Purpose
Compile-only test for lowering a partially repeated vector literal into one scalar broadcast plus a mask-driven merge, rather than a long sequence of inserts.

## Important APIs/Data Structures
The central vector typedef is `vnx16df`. The worker set is `f_vnx16df`. and each function constructs a 16-lane literal with the first five lanes set to one scalar and the rest to another.

## Control Flow
Compilation only: GCC expands the literal, then DejaGnu scans the assembly for the expected recipe of broadcast, index generation, mask compare, and final merge. For this file the terminal merge mnemonic is `vfmerge.vfm`.

## Dependencies
Headers/includes: `stdint-gcc.h`. Key test options: `-march=rv64gcv -mabi=lp64d`.

## Integration Points
The file integrates tightly with the RV64GCV backend through the dg-final mnemonic counts and only indirectly with the runtime harness through its companion run test.

## Risks
This is a pattern-matching backend test. If the compiler learns a different but valid constant-materialization strategy, the scan counts may need maintenance even though generated code stays correct.

## Test/Build Signals
Test mode is `compile`. DejaGnu options: `-march=rv64gcv -mabi=lp64d`. Scan/build signals: scan-assembler-times {vfmv\.v\.f} 1; scan-assembler-times {vid\.v} 1; scan-assembler-times {vmsgtu\.vi} 1; scan-assembler-times {vfmerge\.vfm} 1
