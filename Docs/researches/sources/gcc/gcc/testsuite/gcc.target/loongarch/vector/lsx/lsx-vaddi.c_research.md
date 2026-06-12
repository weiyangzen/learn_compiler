# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vaddi.c

## Purpose
This file tests the immediate-add LSX intrinsics that add a small unsigned immediate to every lane of a vector.

## Important APIs/data structures
The file uses `__m128i` vector storage and `ASSERTEQ_64` checks. The main APIs are `__lsx_vaddi_bu`, `__lsx_vaddi_hu`, `__lsx_vaddi_wu`, and `__lsx_vaddi_du`, each exercised with several distinct immediate constants such as `0x3`, `0x1f`, and `0x19`.

## Control flow
`main` executes a series of immediate-add cases. Each case sets one input vector and one expected output vector, calls a specific `vaddi` intrinsic with a literal immediate, and checks the result. The file walks through byte, halfword, word, and doubleword forms and uses inputs that expose carry behavior within each lane width.

## Dependencies
It depends on the LSX intrinsic header, the runtime assertion harness, and correct immediate encoding/lowering by GCC. The use of literals in the intrinsic calls also exercises frontend constant-argument validation for the immediate range.

## Integration points
The test validates not just vector arithmetic semantics but also the immediate-form interface exposed by the LSX intrinsics. It complements `lsx-builtin.c`, where the immediate forms are only checked for mnemonic emission.

## Risks
The file primarily covers legal immediates and sampled data patterns; it does not stress invalid immediate diagnostics or exhaustive overflow cases. Because expected vectors are handwritten, readability is limited.

## Test/build signals
The source passes when it compiles and every immediate-add case satisfies `ASSERTEQ_64`. Any failure would indicate either wrong lane arithmetic or incorrect immediate-form lowering.
