# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/vec_extract-2.c

## Purpose
This compile-only vlmax test generates fixed extracts plus variable extracts over mid-sized vlmax vectors for 32-byte vectors. It verifies that GCC lowers lane extraction for signed integer plus floating-point vectors to RVV slide-down plus scalar move instructions.

## Important APIs/Data Structures
- Vector typedefs declared in-file include `vnx4di`, `vnx8si`, `vnx16hi`, `vnx32qi`, `vnx16hf`, `vnx8sf`, `vnx4df`.
- `VEC_EXTRACT` creates fixed-index extractors, while `VEC_EXTRACT_VAR2` creates variable-index extractors that accept an `int16_t` index.
- Test expansion is driven by `TEST_ALL2` and `TEST_ALL_VAR2`.

## Control Flow
Macro expansion creates one function per selected fixed index and one variable-index function per vector type. At compile time, constant indices should become `vslidedown.vi`, variable indices should become `vslidedown.vx`, and the chosen lane should then be transferred into a scalar return register.

## Dependencies
- Includes <stdint-gcc.h>.
- Uses RVV configuration that implies `m2` behavior for this vector size.
- The floating/half-precision forms additionally require `zvfh` as indicated by the test directives.
- Relies on `-Wno-pedantic` because GCC vector indexing syntax is intentionally exercised.

## Integration Points
These files are compiled directly by DejaGnu and also included by the `vec_extract` runtime harnesses, so they serve both as assembly-shape regressions and as the implementation body that runtime tests execute.

## Risks
- Variable-index helpers have no in-file bounds checks, so they intentionally trust the caller to stay within the vector length.
- Assembler count expectations are sensitive to backend combine changes.
- The signed/floating variant expects both integer scalar moves (`vmv.x.s`) and floating scalar moves (`vfmv.f.s`) after extraction, and explicitly rejects `sext`.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-additional-options "-march=rv64gcv_zvfh -mabi=lp64d -Wno-pedantic" } */`
- `/* { dg-final { scan-assembler-times {vset[i]*vli\s+[a-z0-9,]+,\s*e8,\s*m2,\s*ta,\s*ma} 6 } } */`
- `/* { dg-final { scan-assembler-times {vset[i]*vli\s+[a-z0-9,]+,\s*e16,\s*m2,\s*ta,\s*ma} 12 } } */`
- `/* { dg-final { scan-assembler-times {vset[i]*vli\s+[a-z0-9,]+,\s*e32,\s*m2,\s*ta,\s*ma} 12 } } */`
- `/* { dg-final { scan-assembler-times {vset[i]*vli\s+[a-z0-9,]+,\s*e64,\s*m2,\s*ta,\s*ma} 10 } } */`
- `/* { dg-final { scan-assembler-times {\tvslidedown.vi} 26 } } */`
- `/* { dg-final { scan-assembler-times {\tvslidedown.vx} 7 } } */`
- `/* { dg-final { scan-assembler-times {\tvfmv.f.s} 17 } } */`
- `/* { dg-final { scan-assembler-times {\tvmv.x.s} 23 } } */`
- `/* { dg-final { scan-assembler-not {\tsext} } } */`
