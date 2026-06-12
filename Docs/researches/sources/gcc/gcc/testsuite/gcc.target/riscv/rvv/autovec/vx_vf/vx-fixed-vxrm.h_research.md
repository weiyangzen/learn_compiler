# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vx-fixed-vxrm.h

## Purpose
This header is the helper layer for fixed-point RVV tests that verify explicit `vxrm` rounding-mode control. It packages the load-call-store pattern around `riscv_vector.h` intrinsics so the tiny compile-only drivers only need to choose types, element width, and the intrinsic name under test.

## Important APIs/data structures
Its exported state is the global arrays `go[VL]` and `ga[VL]`, plus the macro pair `DEF_FIXED_BINARY_VX` and `DEF_FIXED_BINARY_VX_WRAP`. The generated function takes template parameters `VT`, `T`, `ES`, `SX`, `VXRM`, and `FUNC`, loads `ga` with `__riscv_vle...`, seeds a temporary vector object through a scalar alias `T *bp = (T *)&b`, calls the selected intrinsic with an explicit rounding-mode enum, and stores the result back to `go`.

## Control flow
Each expansion emits one `noinline` function. That function loads the source vector, initializes every lane of the second operand to `123`, calls the supplied RVV intrinsic `FUNC(a, b, VXRM, VL)`, and writes the result to global memory. There is no runtime `main`; compile-only drivers use the generated function bodies as code-generation specimens for assembler scanning.

## Dependencies
The direct dependency is `riscv_vector.h`. The header also depends on driver-provided macros such as `VL`, `VT`, `T`, `ELEM_SIZE`, `SUFFIX`, and `FUNC`, and on the target toolchain exposing the `__RISCV_VXRM_*` enumerators and the matching RVV intrinsic signatures.

## Integration points
All `vx-fixed-vxrm-1-*.c` files include this header and then instantiate it four times, once per rounding mode. In the broader testsuite it is the mechanism that links a high-level intrinsic call to low-level expectations about emitted `csrwi vxrm,*` instructions.

## Risks
The vector-to-scalar alias `T *bp = (T *)&b` is a deliberate low-level trick, but it depends on GCC's handling of RVV vector types and aliasing expectations. The global arrays are shared test scaffolding, so any future attempt to reuse this helper in a multi-function runtime context would need to account for that shared mutable state.

## Test/build signals
This helper has no `dg-*` directives of its own. Its success is measured entirely by downstream compile-only tests that scan emitted assembly for the expected `vxrm` CSR writes and fixed-point vector instructions.
