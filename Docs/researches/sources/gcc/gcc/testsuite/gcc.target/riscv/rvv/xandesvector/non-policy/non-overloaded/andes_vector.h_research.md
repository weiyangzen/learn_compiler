# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/xandesvector/non-policy/non-overloaded/andes_vector.h

## Purpose
Wraps the public Andes RVV header for testsuite use. It forces GCC's local `stdint-gcc.h` before `include_next <andes_vector.h>` so RV32/RV64 tests can compile without depending on the target C library layout.

## Important APIs/data structures
- Preprocessor symbols: _GCC_WRAP_STDINT_H, _ANDES_VECTOR_WRAP_H.

## Control flow
Each wrapper is straight-line: it forwards arguments directly to one Andes intrinsic variant and returns the result, so the only meaningful flow is the compile-time expansion across overload and policy forms.

## Dependencies
Direct includes: "stdint-gcc.h". The Andes tests depend on backend support for the advertised extension (`xandesvdot`, `xandesvpackfph`, `xandesvbfhcvt`, or `xandesvsintload`) plus the wrapped `andes_vector.h` declarations.

## Integration points
This file integrates the frontend intrinsic declarations with the RISC-V backend's pattern selection by demanding that the final assembly contain the named Andes opcode.

## Risks
Coverage is compile-only and wrapper-based, so it will not catch runtime semantic issues in the custom operation beyond whether GCC accepts the intrinsic and emits the expected opcode. The header relies on include-order tricks (`_GCC_WRAP_STDINT_H`, `include_next`), which can be fragile if the testsuite include path or wrapper conventions change.

## Test/build signals
No final scan directives are present, so compile success is the primary signal.
