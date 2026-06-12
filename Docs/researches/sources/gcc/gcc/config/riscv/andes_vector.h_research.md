# Research: sources/gcc/gcc/config/riscv/andes_vector.h

## Purpose
Exposes a public header for Andes vector intrinsics by defining feature-test macros for Andes custom vector extensions and then pulling in the general RISC-V vector intrinsic header.

## Important APIs/data structures
- Feature macros `__riscv_intrinsic_xandesvbfhcvt`, `__riscv_intrinsic_xandesvdot`, `__riscv_intrinsic_xandesvpackfph`, and `__riscv_intrinsic_xandesvsintload`.
- Include of `<riscv_vector.h>`.

## Control flow
The header only participates at preprocessing time. Source files including it gain Andes capability macros and the full baseline RVV intrinsic declarations.

## Dependencies
Depends on the standard `riscv_vector.h` header and on compiler support for the corresponding Andes intrinsic families.

## Integration points
This is the user-facing include counterpart to the backend registration files. It allows C/C++ code to gate Andes RVV usage via preprocessor checks while reusing the generic RVV header surface.

## Risks
The inline TODO notes a design compromise: it includes all RVV intrinsics rather than an Andes-only surface. That broadens namespace exposure and can hide packaging issues.

## Test/build signals
Header health is validated by preprocessing/compiling programs that include it and use the advertised macros. Missing backend support would normally appear later as builtin resolution failures.
