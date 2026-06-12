# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/merge_run-4.c

## Purpose
This is a RISC-V RVV runtime regression driver for large fixed-size merge patterns. It validates that helper functions from the unlisted `merge-4.c` produce an alternating lane merge across many integer and floating-point vector widths up to 128 bytes.

## Important APIs/Data Structures
The file uses vector typedefs such as `vnx128qi`, `vnx64hi`, `vnx32si`, `vnx16di`, `vnx64hf`, `vnx32sf`, and `vnx16df`, plus opaque entry points `merge0` through `merge10`. `main` allocates explicit input, expected, and output vectors and compares them element by element.

## Control Flow
`main` constructs two source vectors per type, where one vector is a simple ascending series and the other is an offset series. It calls the corresponding `merge*` function, then loops over every lane and aborts immediately on the first mismatch.

## Dependencies
The file depends directly on `merge-4.c`, which is included as source and is not part of the allowed subset, so its implementation must be treated as opaque. It also depends on GCC vector extensions, `__builtin_abort`, and dejagnu directives for `riscv_v` execution with `-O3 -mrvv-vector-bits=zvl`.

## Integration Points
This test is part of GCC's RVV autovectorization testsuite and integrates by exercising code generated for merge idioms under a run-based harness rather than by scanning assembly. Its value is confirming semantic correctness across signed, unsigned, and floating-point element types at VLMax-sized fixed vectors.

## Risks
Because the included implementation file is outside the allowed subset, the exact merge lowering strategy cannot be confirmed here. Floating-point checks use direct equality, which is acceptable for these literal lane moves but would be fragile if arithmetic were introduced.

## Test/Build Signals
The file is marked `dg-do run` and requires `riscv_v`. A passing run means every checked lane matches the expected alternating merge sequence; any failure terminates via `__builtin_abort`.
