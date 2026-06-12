# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/and-2.c

## Purpose
This compile-only VLS autovec test verifies vector/immediate bitwise AND with `-16` across integer vector sizes from bytes up to the `zvl4096b` envelope supported by each element width.

## Important APIs/Data Structures
- The file includes `def.h` and uses `DEF_OP_VI_M16` as its generator macro.
- The generated matrix covers `int8_t`, `int16_t`, `int32_t`, and `int64_t` vectors.
- Each generated function combines the literal immediate `-16`.

## Control Flow
Macro expansion produces a bank of elementwise AND functions. GCC should lower them directly to `vand.vi` with `-16` without extra CSR traffic or scalarization.

## Dependencies
- Includes "def.h".
- Requires RVV with disabled instruction scheduling in the test options to keep assembly matching stable.
- Uses `-mrvv-max-lmul=m8` and `zvl4096b` to cover wide fixed-length vectors.

## Integration Points
These files are primitive-operation regressions in the RVV VLS suite. They provide baseline coverage for bitwise lowering that larger algebraic optimizations may later rely on.

## Risks
- The test checks instruction shape only, not runtime semantics.
- Immediate-form tests are sensitive to backend legality rules for constant materialization.
- Because the function bodies come from `def.h`, source-local diagnostics are limited.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -fno-schedule-insns -fno-schedule-insns2 -mrvv-max-lmul=m8" } */`
- `/* { dg-final { scan-assembler-times {vand\.vi\s+v[0-9]+,\s*v[0-9]+,\s*-16} 42 } } */`
- `/* { dg-final { scan-assembler-not {csrr} } } */`
