# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/abi-call-return.c

## Purpose
This compile-only test verifies how RVV mask, data, and tuple values are returned from a callee and materialized by the caller side of the ABI.

## Important APIs/Data Structures
The `FOO_` macro builds simple `foo_<type>` functions that return `*out`. The interesting part is not the C logic but the expected load forms (`vlm.v`, `vle8.v`, `vl1re8.v`, `vl2re8.v`, `vl4re8.v`, `vl8re8.v`) that show which register groups GCC uses for returns.

## Control Flow
Each generated function loads one object through a typed pointer and returns it immediately. The surrounding regex comments pin the expected return-path load instruction for each type class.

## Dependencies
The file depends on `riscv_vector.h`, RVV-enabled target options, and DejaGnu `check-function-bodies`.

## Integration Points
It validates the other side of the vector ABI exercised by the call-argument tests: instead of marshalling into parameters, GCC must reconstruct the correct return register group for each RVV type.

## Risks
Regressions would usually show up as the wrong load width/group, incorrect mask register handling, or mis-returned tuple fragments that only become visible when the caller reinterprets the returned object.

## Test/Build Signals
mode: compile  options: "-march=rv64gcv -mabi=lp64d -O1"  post-compile checks: check-function-bodies "**" ""
