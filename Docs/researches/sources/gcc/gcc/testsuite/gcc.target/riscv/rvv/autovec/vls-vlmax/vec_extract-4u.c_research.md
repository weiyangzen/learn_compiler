# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/vec_extract-4u.c

## Purpose
This compile-only vlmax test generates fixed extracts plus variable extracts over the widest vlmax vectors in this subset for 128-byte vectors. It verifies that GCC lowers lane extraction for unsigned integer vectors to RVV slide-down plus scalar move instructions.

## Important APIs/Data Structures
- Vector typedefs declared in-file include `vnx16di`, `vnx32si`, `vnx64hi`, `vnx128qi`.
- `VEC_EXTRACT` creates fixed-index extractors, while `VEC_EXTRACT_VAR4` creates variable-index extractors that accept an `int64_t` index.
- Test expansion is driven by `TEST_ALL4` and `TEST_ALL_VAR4`.

## Control Flow
Macro expansion creates one function per selected fixed index and one variable-index function per vector type. At compile time, constant indices should become `vslidedown.vi`, variable indices should become `vslidedown.vx`, and the chosen lane should then be transferred into a scalar return register.

## Dependencies
- Includes <stdint-gcc.h>.
- Uses RVV configuration that implies `m8` behavior for this vector size.
- Only integer vector typedefs are present in this variant.
- Relies on `-Wno-pedantic` because GCC vector indexing syntax is intentionally exercised.

## Integration Points
These files are compiled directly by DejaGnu and also included by the `vec_extract` runtime harnesses, so they serve both as assembly-shape regressions and as the implementation body that runtime tests execute.

## Risks
- Variable-index helpers have no in-file bounds checks, so they intentionally trust the caller to stay within the vector length.
- Assembler count expectations are sensitive to backend combine changes.
- The unsigned variant also checks post-extraction zero-extension patterns (`andi`, `slli`, `srli`) rather than sign extension.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-additional-options "-march=rv64gcv -mabi=lp64d -Wno-pedantic" } */`
- `/* { dg-final { scan-assembler-times {vset[i]*vli\s+[a-z0-9,]+,\s*e8,\s*m8,\s*ta,\s*ma} 7 } } */`
- `/* { dg-final { scan-assembler-times {vset[i]*vli\s+[a-z0-9,]+,\s*e16,\s*m8,\s*ta,\s*ma} 6 } } */`
- `/* { dg-final { scan-assembler-times {vset[i]*vli\s+[a-z0-9,]+,\s*e32,\s*m8,\s*ta,\s*ma} 6 } } */`
- `/* { dg-final { scan-assembler-times {vset[i]*vli\s+[a-z0-9,]+,\s*e64,\s*m8,\s*ta,\s*ma} 5 } } */`
- `/* { dg-final { scan-assembler-times {\tvslidedown.vi} 11 } } */`
- `/* { dg-final { scan-assembler-times {\tvslidedown.vx} 9 } } */`
- `/* { dg-final { scan-assembler-times {\tvmv.x.s} 24 } } */`
- `/* { dg-final { scan-assembler-times {\tandi\ta0,a0,0xff} 7 } } */`
- `/* { dg-final { scan-assembler-times {\tslli\ta0,a0,48} 6 } } */`
- `/* { dg-final { scan-assembler-times {\tsrli\ta0,a0,48} 6 } } */`
