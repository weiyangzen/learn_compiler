# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/combine-merge-10.c

## Purpose
This compile-only VLS autovec test checks irregular repeated-lane selection over int32_t vectors where a simple contiguous slide is not enough and GCC should synthesize a mask-driven merge.

## Important APIs/Data Structures
- The file includes `def.h` and uses `DEF_REPEAT` to spell an explicit per-lane source pattern.
- The pattern shape is `mostly-`var1` prefix with `var0` tail`.
- The expected helper instruction family is `vmv.v.x` + `vid.v` + `vmsgtu*` + `vmerge.vxm`.

## Control Flow
The generated masks keep `var1` for most lanes and switch to `var0` only near the tail, so GCC should form a tail predicate and blend with `vmerge.vxm`.

## Dependencies
- Includes "def.h".
- Requires RVV with `-mrvv-max-lmul=m8` and optimized compilation.
- Depends on `DEF_REPEAT` from `def.h` to materialize the explicit lane source sequence.

## Integration Points
These files complement the contiguous `combine-*` tests by exercising the path where GCC must build a predicate and merge scalar/vector sources rather than relying on a pure slide.

## Risks
- Pattern readability is poor because the source is a very long lane list.
- The exact `vmsgtu` predicate-building sequence is implementation-specific and can change with backend rewrites.
- No runtime semantics are checked here.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -mrvv-max-lmul=m8" } */`
- `/* { dg-final { scan-assembler-times {vmv\.v\.x} 6 } } */`
- `/* { dg-final { scan-assembler-times {vid\.v} 6 } } */`
- `/* { dg-final { scan-assembler-times {vmsgtu} 6 } } */`
- `/* { dg-final { scan-assembler-times {vmerge\.vxm} 6 } } */`
