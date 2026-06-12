# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfrstpi.c

## Purpose
This source validates the immediate-form LSX bit-manipulation intrinsics `__lsx_vfrstpi_b` and `__lsx_vfrstpi_h`. The immediate operand is part of the tested contract, so the file checks both data-path behavior and constant-operand handling.

## Important APIs/Data Structures
- `__lsx_vfrstpi_b(__m128i, __m128i, imm)`: byte-form intrinsic with an immediate selector.
- `__lsx_vfrstpi_h(__m128i, __m128i, imm)`: halfword-form intrinsic with an immediate selector.
- `__m128i`: integer vector type for operands and results.
- `ASSERTEQ_64(__LINE__, expected, actual)`: compares the final 128-bit result as two 64-bit chunks.
- Immediate constants such as `0x5`, `0xb`, and `0x7` are hardcoded at each call site.

## Control Flow
- The function alternates among multiple immediate values and between `_b` and `_h` forms.
- Each case writes the vector operands, writes the expected result, invokes the intrinsic with a literal immediate, and checks immediately.
- There are no loops, so every immediate case is spelled out explicitly.

## Dependencies
- `../simd_correctness_check.h`.
- `<lsxintrin.h>`.
- GCC testsuite option handling.

## Integration Points
- Part of the LoongArch LSX target regression suite.
- Validates backend support for immediate-constrained intrinsic forms, which often have stricter codegen requirements than register-only forms.
- Complements `lsx-vfrstp.c` by testing the immediate operand family.

## Risks
- The immediate meaning is not documented in the source, so reviewers must infer semantics from results.
- Because each case hardcodes both data and immediate operands, the file is verbose and difficult to audit manually.
- The filename again understates the dual scope, since both `_b` and `_h` forms are present.

## Test/Build Signals
- Compiled with `-mlsx -w -fno-strict-aliasing`.
- `ASSERTEQ_64` provides line-precise failure reporting.
- Passing indicates GCC handles the immediate-form LSX intrinsics and their encoded selector values correctly.
