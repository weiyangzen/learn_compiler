# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/vec_set-run.c

## Purpose
This runtime harness validates integer plus single/double-precision setters across all size classes by checking that each generated setter returns a vector identical to the input except at the selected lane.

## Important APIs/Data Structures
- Includes `vec_set-1.c` through `vec_set-4.c` and calls the generated setters directly.
- `CHECK` builds one verifier per fixed-index setter and `CHECK_VAR` builds one verifier per variable-index setter.
- `RUN_ALL` and `RUN_ALL_VAR` enumerate the exact type/index matrix executed by `main`.

## Control Flow
For each case, the harness fills a vector with ascending lane numbers, calls the setter with replacement value `77`, and asserts that only the targeted lane changed. Variable-index checks iterate every legal lane index for each vector type.

## Dependencies
- Requires an RVV runtime target; the half-precision variant additionally requires `riscv_zvfh`.
- Uses `assert` as the runtime oracle.
- Depends on the included compile-time files for the actual setter implementations.

## Integration Points
This is the semantic companion to the compile-only `vec_set-*` files. Compile-time sources check code shape; this harness checks returned-vector correctness.

## Risks
- Runtime success does not prove the exact slide-up instruction sequence that the compile-only tests require.
- The half-precision harness only covers `_Float16`; all other element kinds live in the non-`zvfh` harness.
- The included-source pattern makes this harness sensitive to any change in the setter generators.

## Test/Build Signals
- `/* { dg-do run { target { riscv_v } } } */`
- `/* { dg-additional-options "-std=c99 -Wno-pedantic" } */`
