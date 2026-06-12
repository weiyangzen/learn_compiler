# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/riscv_vector.h

## Purpose
Wraps the public RVV header so GCC tests can include vector intrinsics without depending on the host C library `stdint.h` layout.

## Important APIs/Data Structures
Key symbols: _GCC_WRAP_STDINT_H, _RISCV_VECTOR_WRAP_H.

## Control Flow
the file is intentionally minimal: it sets target options, compiles a small kernel, and lets DejaGnu validate the expected outcome.

## Dependencies
- local/system includes: stdint-gcc.h.

## Integration Points
- reuses neighboring testsuite helpers: stdint-gcc.h.

## Risks
- the reduced reproducer is intentionally narrow, so unrelated backend heuristic shifts can still affect the expected code shape.

## Test/Build Signals
- validation is compile success under the listed target options
