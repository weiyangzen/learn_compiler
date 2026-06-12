# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfadd_s.c

## Purpose
This file is the single-precision companion to `lsx-vfadd_d.c`. It validates LSX float-lane add, multiply, subtract, and divide semantics through exact 32-bit bit-pattern comparisons.

## Important APIs/Data Structures
- The file covers `__lsx_vfadd_s`, `__lsx_vfmul_s`, `__lsx_vfsub_s`, and `__lsx_vfdiv_s`.
- `__m128` is the primary vector type under test.
- `ASSERTEQ_32` is used instead of `ASSERTEQ_64`, matching the 32-bit lane width.
- Integer writes through `((int *)&__m128_opX[idx])` allow explicit control over float payloads, including special values and noncanonical patterns.

## Control Flow
- `main` is organized as a linear progression of arithmetic examples.
- Each example populates two input vectors lane-by-lane, calls one intrinsic, and immediately asserts the expected 32-bit output pattern.
- As in the double-precision file, the filename names only the first operation even though the file exercises the broader floating arithmetic family.

## Dependencies
- Depends on `lsxintrin.h` and the shared correctness header.
- Uses the standard runtime flags `-mlsx -w -fno-strict-aliasing`.

## Integration Points
- Guards LoongArch LSX single-precision arithmetic lowering and runtime semantics in GCC.
- Especially useful for preserving special-case float handling where source values are easier to express as raw integers than as C floating literals.

## Risks
- The dense raw-bit setup is harder to audit than symbolic float constants.
- Because the file covers multiple operations, a future targeted regression may require careful narrowing to identify the failing section quickly.

## Test/Build Signals
- LSX-enabled compilation is required.
- Runtime success is based on `ASSERTEQ_32`.
- The absence of assembler scans means the test constrains semantics, not exact emitted mnemonics.
