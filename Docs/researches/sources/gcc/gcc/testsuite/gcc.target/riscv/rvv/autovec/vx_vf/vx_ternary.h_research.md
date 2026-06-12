# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vx_ternary.h

## Purpose
This header defines the macro-generated loop bodies used by ternary `vx_vf` runtime tests such as `vmacc` and `vmadd`. It is the executable template layer that turns a type, operator pair, and operation name into a concrete function that the per-test drivers can run through the shared harness.

## Important APIs/Data Structures
- Includes `<stdint.h>` and conditionally defines `HAS_INT128`, `uint128_t`, and `int128_t` when `__riscv_xlen == 64`.
- `DEF_VX_TERNARY_CASE_0` emits a function named `test_vx_ternary_<NAME>_<T>_case_0` with signature `(T *restrict vd, T *restrict vs2, T rs1, unsigned n)`.
- `DEF_VX_TERNARY_CASE_1` emits the companion `case_1` form with the same argument shape.
- `RUN_VX_TERNARY_CASE_0[_WRAP]` and `RUN_VX_TERNARY_CASE_1[_WRAP]` provide consistent call-site macros for the generated functions.
- `TEST_TERNARY_VX_SIGNED_0(T)` and `TEST_TERNARY_VX_UNSIGNED_0(T)` expand a standard family of `macc`, `madd`, `nmsac`, and `nmsub` tests for a single type.

## Control Flow
Both generated cases are simple counted loops over `i < n`. `case_0` updates `vd[i]` with `vd[i] OP_2 vs2[i] OP_1 rs1` and then returns the last `vs2` element, which looks like a deliberate way to keep the loop result observable; `case_1` updates `vd[i]` with `vs2[i] OP_2 rs1 OP_1 vd[i]` and returns `void`.

## Dependencies
The header depends on `__riscv_xlen` being available from the target configuration and on the includer choosing operators and names that produce valid C expressions after macro substitution. It also assumes the consumer provides datasets and a harness that match the `(vd, vs2, rs1, n)` calling convention.

## Integration Points
The listed `vx_vmacc-run-1-*` files use `DEF_VX_TERNARY_CASE_0_WRAP`, while the listed `vx_vmadd-run-1-*` files use `DEF_VX_TERNARY_CASE_1_WRAP`; both then delegate execution to `vx_ternary_run.h`. The conditional 128-bit typedefs suggest the same header is meant to support broader RVV ternary coverage beyond the small subset in this work item.

## Risks
Because everything is macro-generated, debugging the expanded function names and expressions can be awkward. `case_0` reads `vs2[i - 1]` on return, so a zero-length call would be invalid, although the listed datasets all fix `N` at `16`. The `restrict` qualifiers also mean accidental aliasing between `vd` and `vs2` would make behavior undefined.

## Test/Build Signals
This file carries no direct DejaGnu directives. Its build signal is indirect: the per-operation run files compile only if these macros expand into valid functions, and the harness passes only if the generated loops reproduce the expected ternary tables exactly.
