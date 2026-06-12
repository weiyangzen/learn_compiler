# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/init-repeat-sequence-2.c

## Purpose
This test extends the alternating repeat-sequence coverage to signed 16-bit integer vectors. Its goal is to prove that fixed-length `int16_t` repeat initialization still maps to efficient RVV scalar-move construction across larger lane widths.

## Important APIs/Data Structures
The only visible API is `DEF_REPEAT` from `def.h`. The instantiated types are `v4hi` through `v2048hi`, all carrying the same `var0, var1` alternating pattern.

## Control Flow
No handwritten control structures are present. The test flow is macro expansion, compilation with `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -mrvv-max-lmul=m8`, then an assembler scan that expects `vmv.v.x` 10 times and forbids `vmv1r.v`.

## Dependencies
This file depends on `def.h`, DejaGnu's compile-and-scan machinery, and RVV code generation for fixed-length 16-bit vectors. The lack of direct function definitions means the real helper signatures are delegated to the macro layer.

## Integration Points
It integrates with the same repeat-pattern lowering path as the byte tests, but on 16-bit element widths where register packing and immediate handling can differ. The file contributes coverage for signed halfword vector construction.

## Risks
As with the neighboring repeat-sequence tests, exact scan counts can break from benign backend refactors. The width coverage is broad enough that a change affecting only a subset of widths may be hard to diagnose from the final count alone.

## Test/Build Signals
The only required build action is compilation. Passing signals are one successful compile, 10 `vmv.v.x` matches, and no `vmv1r.v` match in the final assembly.
