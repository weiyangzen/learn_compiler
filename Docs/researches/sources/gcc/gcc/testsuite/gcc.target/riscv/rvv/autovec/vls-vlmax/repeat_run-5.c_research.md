# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/repeat_run-5.c

## Purpose
This runtime harness validates the mixed dynamic/immediate repetition pattern from `repeat-5.c`. It checks that every vector alternates between the argument `a` and the literal `-88`.

## Important APIs/Data Structures
The file includes `repeat-5.c`, giving access to `vnx2qi` through `vnx128qi` and the `f_vnx*qi` helpers. Output is examined through byte arrays sized to each vector type.

## Control Flow
`main` sets `a = -122`, invokes each helper, and checks each lane based on parity. Even indices must equal `a`; odd indices must equal `-88`.

## Dependencies
It depends on `repeat-5.c`, GCC vector layout rules, and the RVV runtime environment. The helper definitions are in the same translation unit due to source inclusion.

## Integration Points
This file pairs with the compile-time codegen assertions in `repeat-5.c`. It proves that using a literal constant in every other lane still yields the intended observable pattern.

## Risks
The runtime test cannot detect whether the backend used the efficient pattern expected by the compile-only counterpart. The scope is limited to one constant and byte vectors.

## Test/Build Signals
The pass condition is that all helper outputs alternate exactly between `-122` and `-88`. Any mismatch aborts the program.
