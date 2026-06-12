# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vnori.c

## Purpose
Validates bitwise NOR with an 8-bit immediate broadcast over all byte lanes. The test confirms that `vnori_b` applies the immediate byte-wise and inverts the OR result correctly across zero, all-ones, and mixed byte patterns.

## Important APIs/Data Structures
- `__lsx_vnori_b(__m128i, imm)`
- `__m128i`
- `ASSERTEQ_64`

## Control Flow
`main()` is a compact sequence of immediate-specific cases. Each block sets a source vector, writes the expected result of `~(src | imm_byte)`, calls `__lsx_vnori_b` with a literal immediate, and asserts. The immediate changes per case to cover different bit patterns.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- `-mlsx -w -fno-strict-aliasing`

## Integration Points
This is the immediate-form companion to `lsx-vnor.c`. It ensures GCC not only emits the correct logic operation but also encodes the immediate operand correctly.

## Risks
- Immediate handling bugs outside the chosen literal set could remain undetected.
- The byte-broadcast nature is inferred from expected values; there are no explanatory comments in the source.

## Test/Build Signals
- LSX support is mandatory for build/run.
- Assertion lines identify both the input pattern and immediate that failed.
