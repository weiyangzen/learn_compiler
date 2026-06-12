# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/vsetvl_bug-1.c

## Purpose
Captures a regression case for RVV vsetvl insertion. The source is small but intentionally shaped to preserve a previously failing CFG, loop, or optimization interaction in the testsuite.

## Important APIs/data structures
- Functions/wrappers: f.
- Named typedef/aggregate tokens visible in the file: a_struct.

## Control flow
Top-level entry points are f. The file contains 2 loop construct(s), which is the main place where vector configuration reuse or reinsertion is exercised. Control reaches vector code through 4 `if`/`else` decision point(s).

## Dependencies
Build options require RISC-V targets/features such as scalable, rv64gcv_zvl256b, lp64, m8, zvl. The RVV tests depend on `riscv_vector.h`, the DejaGnu `dg-*` harness, and a GCC configuration that recognizes the requested `-march`, `-mabi`, and vector-bit settings.

## Integration points
The testcase connects C intrinsic usage to GCC's RVV `insert-vsetvl` and instruction selection passes; success is measured by final assembly or RTL-dump shape rather than by execution.

## Risks
These files are tightly coupled to current `insert-vsetvl` heuristics; changes to CFG cleanup, loop unrolling, or tail-policy defaults can shift the expected `vsetvli` count.

## Test/build signals
DejaGnu directives present: /* { dg-do compile } */, /* { dg-options "-mrvv-vector-bits=scalable -march=rv64gcv_zvl256b -mabi=lp64 -mrvv-max-lmul=m8 -mrvv-vector-bits=zvl -O2" } */. Compilation is driven by options such as -mrvv-vector-bits=scalable -march=rv64gcv_zvl256b -mabi=lp64 -mrvv-max-lmul=m8 -mrvv-vector-bits=zvl -O2. No final scan directives are present, so compile success is the primary signal.
