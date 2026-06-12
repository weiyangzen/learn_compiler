# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/and_u16.c

## Purpose
Checks SVE bitwise-AND intrinsics for the signed or unsigned lane shape in the filename across merge (`_m`), zeroing (`_z`), and passthrough (`_x`) predicate forms, including vector, scalar-register, and immediate operands. It also checks constant-mask canonicalization paths that prefer zero-extension instructions over a literal `and`.

## Important APIs/Data Structures
- Source include surface: `test_sve_acle.h`
- SVE/scalar types exercised: `svuint16_t`, `uint16_t`
- Test harness macros: `TEST_UNIFORM_Z` (uniform vector-result harness), `TEST_UNIFORM_ZX` (vector result with scalar/register operand harness)
- ACLE entry points under test: `svuint16_t`, `svand_u16_m`, `svand_m`, `svand_n_u16_m`, `svand_u16_z`, `svand_z`, `svand_n_u16_z`, `svand_u16_x`, `svand_x`, `svand_n_u16_x`
- Assembly forms expected in comments: `and`, `mov`, `movprfx`, `uxtb`

## Control Flow
- There is no normal runtime control flow. The file is a flat list of macro-expanded functions, each representing one lowering scenario.
- The scenarios are named to distinguish tieing, untied destinations, predicate mode, operand source, and constant/lane choice: `and_u16_m_tied1`, `and_u16_m_tied2`, `and_u16_m_untied`, `and_w0_u16_m_tied1`, `and_w0_u16_m_untied`, `and_1_u16_m_tied1`, `and_1_u16_m_untied`, `and_m2_u16_m`, `and_255_u16_m_tied1`, `and_255_u16_m_untied`, `and_u16_z_tied1`, `and_u16_z_tied2`, `and_u16_z_untied`, `and_w0_u16_z_tied1`, `and_w0_u16_z_untied`, `and_1_u16_z_tied1`, `and_1_u16_z_untied`, `and_255_u16_z_tied1`, `and_255_u16_z_untied`, `and_u16_x_tied1`, `and_u16_x_tied2`, `and_u16_x_untied`, `and_w0_u16_x_tied1`, `and_w0_u16_x_untied`, `and_1_u16_x_tied1`, `and_1_u16_x_untied`, `and_127_u16_x`, `and_128_u16_x`, `and_255_u16_x`, `and_256_u16_x`, `and_257_u16_x`, `and_512_u16_x`, `and_65280_u16_x`, `and_m127_u16_x`, `and_m128_u16_x`, `and_m255_u16_x`, `and_m256_u16_x`, `and_m257_u16_x`, `and_m512_u16_x`, `and_m32768_u16_x`, `and_5_u16_x`
- When the test runs, GCC compiles the file with `-DCHECK_ASM`, emits assembly for each generated function, and the DejaGnu `check-function-bodies` hook matches that output against the adjacent regex comments.
- The expected sequences also pin down helper instructions around the main opcode: `mov`, `movprfx`, `uxtb`.

## Dependencies
- Header include: `test_sve_acle.h`
- DejaGnu directive: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`

## Integration Points
- This file plugs into GCC's AArch64 SVE ACLE assembly testsuite; the generated functions are compile-only probes rather than runtime tests.
- Each macro invocation pairs a type-specific intrinsic with its overloaded alias to verify both front-end name resolution and backend lowering.
- The comment blocks above each generated function act as regex contracts consumed by `check-function-bodies` during the DejaGnu run.

## Risks
- Immediate tests rely on GCC recognizing canonical masks and emitting the exact specialized form (`uxtb`, `uxth`, or `uxtw`) when profitable.
- The tied/untied cases depend on `movprfx` insertion and register allocation details, so backend rewrites can fail the assembly regex without changing semantics.

## Test/Build Signals
- Generated checks (41): `and_u16_m_tied1`, `and_u16_m_tied2`, `and_u16_m_untied`, `and_w0_u16_m_tied1`, `and_w0_u16_m_untied`, `and_1_u16_m_tied1`, `and_1_u16_m_untied`, `and_m2_u16_m`, `and_255_u16_m_tied1`, `and_255_u16_m_untied`, `and_u16_z_tied1`, `and_u16_z_tied2`, `and_u16_z_untied`, `and_w0_u16_z_tied1`, `and_w0_u16_z_untied`, `and_1_u16_z_tied1`, `and_1_u16_z_untied`, `and_255_u16_z_tied1`, `and_255_u16_z_untied`, `and_u16_x_tied1`, `and_u16_x_tied2`, `and_u16_x_untied`, `and_w0_u16_x_tied1`, `and_w0_u16_x_untied`, `and_1_u16_x_tied1`, `and_1_u16_x_untied`, `and_127_u16_x`, `and_128_u16_x`, `and_255_u16_x`, `and_256_u16_x`, `and_257_u16_x`, `and_512_u16_x`, `and_65280_u16_x`, `and_m127_u16_x`, `and_m128_u16_x`, `and_m255_u16_x`, `and_m256_u16_x`, `and_m257_u16_x`, `and_m512_u16_x`, `and_m32768_u16_x`, `and_5_u16_x`
- Harness macros used: `TEST_UNIFORM_Z` (uniform vector-result harness), `TEST_UNIFORM_ZX` (vector result with scalar/register operand harness)
- Intrinsics referenced: `svuint16_t`, `svand_u16_m`, `svand_m`, `svand_n_u16_m`, `svand_u16_z`, `svand_z`, `svand_n_u16_z`, `svand_u16_x`, `svand_x`, `svand_n_u16_x`
- Types referenced: `svuint16_t`, `uint16_t`
- Expected assembly mnemonics: `and`, `mov`, `movprfx`, `uxtb`
- Signal type: compile-only assembly pattern check; there is no runtime execution path in this file.
