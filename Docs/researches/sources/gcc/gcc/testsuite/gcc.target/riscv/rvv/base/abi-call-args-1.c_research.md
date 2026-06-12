# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/abi-call-args-1.c

## Purpose
This compile-only test verifies how the first RVV mask, data, and tuple arguments are assigned to vector calling-convention registers and how stores are emitted when the callee writes them back out.

## Important APIs/Data Structures
The central API is the `FOO_` macro that expands simple `foo_<type>` wrappers for `vbool1_t`, `vbool2_t`, `vbool4_t`, `vbool8_t`, `vbool16_t`, `vbool32_t`, `vbool64_t`, `vint8mf8_t`, and 11 more. The body only performs `*out = val`, so the generated stores (`vsm.v`, `vse8.v`, `vs1r.v`, `vs2r.v`, `vs4r.v`, `vs8r.v`) reveal how the incoming argument was materialized.

## Control Flow
Each generated function receives one vector or mask argument and one pointer, then immediately stores the incoming value through the pointer. The assembly regex comments are the real oracle: they bind specific type classes to expected RVV store forms and register groups.

## Dependencies
The file depends on `riscv_vector.h`, DejaGnu `check-function-bodies`, and a target that enables RVV plus half-precision support via the selected `-march`/`-mabi` pair.

## Integration Points
This exercises the ABI handoff between C front-end types and backend argument-lowering logic, especially register selection for mask `v0` versus data tuples rooted at `v8` and higher grouped registers.

## Risks
Regressions would show up as wrong argument registers, wrong whole-register store width for grouped tuples, or accidental scalar/stack fallback for types that should stay in vector registers.

## Test/Build Signals
mode: compile  options: "-march=rv64gcv_zvfh -mabi=lp64 -O1"  post-compile checks: check-function-bodies "**" ""
