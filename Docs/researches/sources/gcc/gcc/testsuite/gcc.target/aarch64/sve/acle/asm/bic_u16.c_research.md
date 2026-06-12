# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/bic_u16.c

## Purpose
Checks vector bit-clear intrinsics for the lane type in the filename across merge, zeroing, and passthrough predicate forms, including vector/vector, scalar-register, and immediate operands where present.

## Important APIs/Data Structures
- Source include surface: `test_sve_acle.h`
- SVE/scalar types exercised: `svuint16_t`, `uint16_t`
- Test harness macros: `TEST_UNIFORM_Z` (uniform vector-result harness), `TEST_UNIFORM_ZX` (vector result with scalar/register operand harness)
- ACLE entry points under test: `svuint16_t`, `svbic_u16_m`, `svbic_m`, `svbic_n_u16_m`, `svbic_u16_z`, `svbic_z`, `svbic_n_u16_z`, `svbic_u16_x`, `svbic_x`, `svbic_n_u16_x`
- Assembly forms expected in comments: `bic`, `mov`, `movprfx`, `and`

## Control Flow
- There is no normal runtime control flow. The file is a flat list of macro-expanded functions, each representing one lowering scenario.
- The scenarios are named to distinguish tieing, untied destinations, predicate mode, operand source, and constant/lane choice: `bic_u16_m_tied1`, `bic_u16_m_tied2`, `bic_u16_m_untied`, `bic_w0_u16_m_tied1`, `bic_w0_u16_m_untied`, `bic_1_u16_m_tied1`, `bic_1_u16_m_untied`, `bic_m2_u16_m`, `bic_u16_z_tied1`, `bic_u16_z_tied2`, `bic_u16_z_untied`, `bic_w0_u16_z_tied1`, `bic_w0_u16_z_untied`, `bic_1_u16_z_tied1`, `bic_1_u16_z_untied`, `bic_u16_x_tied1`, `bic_u16_x_tied2`, `bic_u16_x_untied`, `bic_w0_u16_x_tied1`, `bic_w0_u16_x_untied`, `bic_1_u16_x_tied1`, `bic_1_u16_x_untied`, `bic_127_u16_x`, `bic_128_u16_x`, `bic_255_u16_x`, `bic_256_u16_x`, `bic_257_u16_x`, `bic_512_u16_x`, `bic_65280_u16_x`, `bic_m127_u16_x`, `bic_m128_u16_x`, `bic_m255_u16_x`, `bic_m256_u16_x`, `bic_m257_u16_x`, `bic_m512_u16_x`, `bic_m32768_u16_x`, `bic_5_u16_x`
- When the test runs, GCC compiles the file with `-DCHECK_ASM`, emits assembly for each generated function, and the DejaGnu `check-function-bodies` hook matches that output against the adjacent regex comments.
- The expected sequences also pin down helper instructions around the main opcode: `mov`, `movprfx`.

## Dependencies
- Header include: `test_sve_acle.h`
- DejaGnu directive: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`

## Integration Points
- This file plugs into GCC's AArch64 SVE ACLE assembly testsuite; the generated functions are compile-only probes rather than runtime tests.
- Each macro invocation pairs a type-specific intrinsic with its overloaded alias to verify both front-end name resolution and backend lowering.
- The comment blocks above each generated function act as regex contracts consumed by `check-function-bodies` during the DejaGnu run.

## Risks
- Bit-clear lowering is sensitive to operand order and to when GCC chooses `movprfx` for untied destinations.
- Any future canonicalization of immediates or predicate handling could change the visible instruction sequence and break the regex.

## Test/Build Signals
- Generated checks (37): `bic_u16_m_tied1`, `bic_u16_m_tied2`, `bic_u16_m_untied`, `bic_w0_u16_m_tied1`, `bic_w0_u16_m_untied`, `bic_1_u16_m_tied1`, `bic_1_u16_m_untied`, `bic_m2_u16_m`, `bic_u16_z_tied1`, `bic_u16_z_tied2`, `bic_u16_z_untied`, `bic_w0_u16_z_tied1`, `bic_w0_u16_z_untied`, `bic_1_u16_z_tied1`, `bic_1_u16_z_untied`, `bic_u16_x_tied1`, `bic_u16_x_tied2`, `bic_u16_x_untied`, `bic_w0_u16_x_tied1`, `bic_w0_u16_x_untied`, `bic_1_u16_x_tied1`, `bic_1_u16_x_untied`, `bic_127_u16_x`, `bic_128_u16_x`, `bic_255_u16_x`, `bic_256_u16_x`, `bic_257_u16_x`, `bic_512_u16_x`, `bic_65280_u16_x`, `bic_m127_u16_x`, `bic_m128_u16_x`, `bic_m255_u16_x`, `bic_m256_u16_x`, `bic_m257_u16_x`, `bic_m512_u16_x`, `bic_m32768_u16_x`, `bic_5_u16_x`
- Harness macros used: `TEST_UNIFORM_Z` (uniform vector-result harness), `TEST_UNIFORM_ZX` (vector result with scalar/register operand harness)
- Intrinsics referenced: `svuint16_t`, `svbic_u16_m`, `svbic_m`, `svbic_n_u16_m`, `svbic_u16_z`, `svbic_z`, `svbic_n_u16_z`, `svbic_u16_x`, `svbic_x`, `svbic_n_u16_x`
- Types referenced: `svuint16_t`, `uint16_t`
- Expected assembly mnemonics: `bic`, `mov`, `movprfx`, `and`
- Signal type: compile-only assembly pattern check; there is no runtime execution path in this file.
