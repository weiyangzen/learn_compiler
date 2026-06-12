# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vreinterpet-fixed.c

## Purpose
This compile-only intrinsic test verifies that an RVV boolean mask can be reinterpreted as an integer vector and stored without extra control flow or scalar emulation.

## Important APIs/Data Structures
Important APIs are the RVV intrinsics `__riscv_vlm_v_b64`, `__riscv_vreinterpret_v_b64_i8m1`, and `__riscv_vse8_v_i8m1`. The data structures are the RVV opaque vector types `vbool64_t` and `vint8m1_t`, plus the raw input/output buffers.

## Control Flow
The function loads a boolean mask from memory, reinterprets the mask bits as an integer vector, and stores the integer vector back. The control flow is straight-line and exercises the frontend intrinsic mapping rather than autovectorization heuristics.

## Dependencies
Local includes: `riscv_vector.h` Primary test options: `-march=rv64gcv -mabi=lp64d -mrvv-vector-bits=zvl -O3`

## Integration Points
The file integrates directly with RVV intrinsic headers and therefore exercises frontend builtin declarations plus backend lowering of mask reinterpretation and store operations.

## Risks
Main risks are frontend intrinsic signature drift or backend lowering bugs for mask reinterpret casts. Because the function is straight-line and tiny, it offers little redundancy if naming or intrinsic semantics change.

## Test/Build Signals
Test mode is `compile`. No `dg-final` directives appear in this file; its role is to supply reusable definitions to other tests.
