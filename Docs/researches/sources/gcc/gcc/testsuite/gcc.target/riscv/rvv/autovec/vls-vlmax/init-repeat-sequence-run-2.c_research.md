# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/init-repeat-sequence-run-2.c

## Purpose
Runtime validation for a repeated-sequence vector-literal constructor from the companion compile test.

## Important APIs/Data Structures
The file includes `init-repeat-sequence-3.c`, uses the vector typedefs and constructor functions defined there, and compares results with `__builtin_abort`.

## Control Flow
`main` chooses scalar inputs, invokes the included constructor, and then walks every lane to confirm the expected repetition rule: alternating values for the two-scalar case or a four-value cycle for the four-scalar case.

## Dependencies
Headers/includes: `init-repeat-sequence-3.c`. Key test options: `-mrvv-vector-bits=zvl -O3`.

## Integration Points
This is the semantic companion to the compile-only repeated-sequence tests, ensuring the exact included implementation both lowers well and computes the right lane order.

## Risks
Only a subset of the repeated-sequence family has run tests, so backend-only variants still rely purely on instruction-shape checks. The included-source pattern also means refactors must keep constructor names stable.

## Test/Build Signals
Test mode is `unspecified`. DejaGnu options: `-mrvv-vector-bits=zvl -O3`. Scan/build signals: No explicit dg-final scan appears in the file.
