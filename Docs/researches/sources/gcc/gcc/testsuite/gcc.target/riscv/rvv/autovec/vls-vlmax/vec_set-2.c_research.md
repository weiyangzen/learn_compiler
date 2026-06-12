# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/vec_set-2.c

## Purpose
This compile-only vlmax test generates fixed-index and variable-index element setters for 32-byte vectors. It verifies that GCC lowers lane insertion to RVV slide-up operations plus the expected scalar-to-vector move instructions.

## Important APIs/Data Structures
- Vector typedefs declared in-file include `vnx4di`, `vnx8si`, `vnx16hi`, `vnx32qi`, `vnx16hf`, `vnx8sf`, `vnx4df`.
- `VEC_SET` creates fixed-index setters and `VEC_SET_VAR2` creates variable-index setters using an `int16_t` index.
- Test expansion is controlled by `TEST_ALL2` and `TEST_ALL_VAR2`.

## Control Flow
Each generated function receives a vector and a scalar, writes the scalar into the requested lane, and returns the modified vector. Constant indices should lower to `vslideup.vi`, variable indices to `vslideup.vx`, and scalar materialization should use `vmv.v.x` / `vfmv.v.f` plus `vmv.s.x` / `vfmv.s.f` as needed.

## Dependencies
- Includes <stdint-gcc.h>.
- Uses RVV configuration consistent with `m2` for this vector size.
- Requires `zvfh` because `_Float16` coverage is embedded directly in these source files.
- Relies on `-Wno-pedantic` to keep vector element assignment syntax available.

## Integration Points
These setters are compiled directly for assembler-shape checks and also reused by runtime harnesses that validate returned vectors lane-by-lane.

## Risks
- Variable-index setters deliberately omit bounds checking because the goal is backend lowering, not defensive programming.
- Assembler counts are implementation-specific and can shift with backend changes.
- The test couples floating and integer insertion coverage into the same file, which broadens blast radius when one class regresses.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-additional-options "-march=rv64gcv_zvfh -mabi=lp64d -Wno-pedantic" } */`
- `/* { dg-final { scan-assembler-times {vset[i]*vli\s+[a-z0-9,]+,\s*e8,\s*m2,\s*tu,\s*ma} 6 } } */`
- `/* { dg-final { scan-assembler-times {vset[i]*vli\s+[a-z0-9,]+,\s*e16,\s*m2,\s*tu,\s*ma} 12 } } */`
- `/* { dg-final { scan-assembler-times {vset[i]*vli\s+[a-z0-9,]+,\s*e32,\s*m2,\s*tu,\s*ma} 12 } } */`
- `/* { dg-final { scan-assembler-times {vset[i]*vli\s+[a-z0-9,]+,\s*e64,\s*m2,\s*tu,\s*ma} 10 } } */`
- `/* { dg-final { scan-assembler-times {\tvmv.v.x} 19 } } */`
- `/* { dg-final { scan-assembler-times {\tvfmv.v.f} 14 } } */`
- `/* { dg-final { scan-assembler-times {\tvslideup.vi} 26 } } */`
- `/* { dg-final { scan-assembler-times {\tvslideup.vx} 7 } } */`
- `/* { dg-final { scan-assembler-times {\tvfmv.s.f} 3 } } */`
- `/* { dg-final { scan-assembler-times {\tvmv.s.x} 4 } } */`
