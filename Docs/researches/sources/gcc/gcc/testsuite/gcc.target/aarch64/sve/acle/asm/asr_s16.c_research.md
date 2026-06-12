# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/asr_s16.c

## Purpose
Checks arithmetic-right-shift intrinsics for the signed lane width in the filename across merge, zeroing, and passthrough predicates, using vector shift counts, scalar-register counts, and immediate counts.

## Important APIs/Data Structures
- Source include surface: `test_sve_acle.h`
- SVE/scalar types exercised: `svint16_t`, `svuint16_t`, `uint16_t`
- Test harness macros: `TEST_DUAL_Z` (dual-vector operand harness), `TEST_DUAL_Z_REV` (dual-vector reversed/tied operand harness), `TEST_UNIFORM_ZX` (vector result with scalar/register operand harness), `TEST_UNIFORM_Z` (uniform vector-result harness)
- ACLE entry points under test: `svint16_t`, `svuint16_t`, `svasr_s16_m`, `svasr_m`, `svasr_n_s16_m`, `svasr_s16_z`, `svasr_z`, `svasr_n_s16_z`, `svasr_s16_x`, `svasr_x`, `svasr_n_s16_x`
- Assembly forms expected in comments: `asr`, `mov`, `movprfx`, `asrr`

## Control Flow
- There is no normal runtime control flow. The file is a flat list of macro-expanded functions, each representing one lowering scenario.
- The scenarios are named to distinguish tieing, untied destinations, predicate mode, operand source, and constant/lane choice: `asr_s16_m_tied1`, `asr_s16_m_tied2`, `asr_s16_m_untied`, `asr_w0_s16_m_tied1`, `asr_w0_s16_m_untied`, `asr_1_s16_m_tied1`, `asr_1_s16_m_untied`, `asr_15_s16_m_tied1`, `asr_15_s16_m_untied`, `asr_16_s16_m_tied1`, `asr_16_s16_m_untied`, `asr_s16_z_tied1`, `asr_s16_z_tied2`, `asr_s16_z_untied`, `asr_w0_s16_z_tied1`, `asr_w0_s16_z_untied`, `asr_1_s16_z_tied1`, `asr_1_s16_z_untied`, `asr_15_s16_z_tied1`, `asr_15_s16_z_untied`, `asr_16_s16_z_tied1`, `asr_16_s16_z_untied`, `asr_s16_x_tied1`, `asr_s16_x_tied2`, `asr_s16_x_untied`, `asr_w0_s16_x_tied1`, `asr_w0_s16_x_untied`, `asr_1_s16_x_tied1`, `asr_1_s16_x_untied`, `asr_15_s16_x_tied1`, `asr_15_s16_x_untied`, `asr_16_s16_x_tied1`, `asr_16_s16_x_untied`
- When the test runs, GCC compiles the file with `-DCHECK_ASM`, emits assembly for each generated function, and the DejaGnu `check-function-bodies` hook matches that output against the adjacent regex comments.
- The expected sequences also pin down helper instructions around the main opcode: `mov`, `movprfx`, `asrr`.

## Dependencies
- Header include: `test_sve_acle.h`
- DejaGnu directive: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`

## Integration Points
- This file plugs into GCC's AArch64 SVE ACLE assembly testsuite; the generated functions are compile-only probes rather than runtime tests.
- Each macro invocation pairs a type-specific intrinsic with its overloaded alias to verify both front-end name resolution and backend lowering.
- The comment blocks above each generated function act as regex contracts consumed by `check-function-bodies` during the DejaGnu run.

## Risks
- Some zeroing and reversed-operand cases accept `asrr`, so instruction selection and operand-order normalization are part of the contract being tested.
- Shift-count edge values and `movprfx` insertion are encoded directly in the regex comments, making the file sensitive to backend reshaping.

## Test/Build Signals
- Generated checks (33): `asr_s16_m_tied1`, `asr_s16_m_tied2`, `asr_s16_m_untied`, `asr_w0_s16_m_tied1`, `asr_w0_s16_m_untied`, `asr_1_s16_m_tied1`, `asr_1_s16_m_untied`, `asr_15_s16_m_tied1`, `asr_15_s16_m_untied`, `asr_16_s16_m_tied1`, `asr_16_s16_m_untied`, `asr_s16_z_tied1`, `asr_s16_z_tied2`, `asr_s16_z_untied`, `asr_w0_s16_z_tied1`, `asr_w0_s16_z_untied`, `asr_1_s16_z_tied1`, `asr_1_s16_z_untied`, `asr_15_s16_z_tied1`, `asr_15_s16_z_untied`, `asr_16_s16_z_tied1`, `asr_16_s16_z_untied`, `asr_s16_x_tied1`, `asr_s16_x_tied2`, `asr_s16_x_untied`, `asr_w0_s16_x_tied1`, `asr_w0_s16_x_untied`, `asr_1_s16_x_tied1`, `asr_1_s16_x_untied`, `asr_15_s16_x_tied1`, `asr_15_s16_x_untied`, `asr_16_s16_x_tied1`, `asr_16_s16_x_untied`
- Harness macros used: `TEST_DUAL_Z` (dual-vector operand harness), `TEST_DUAL_Z_REV` (dual-vector reversed/tied operand harness), `TEST_UNIFORM_ZX` (vector result with scalar/register operand harness), `TEST_UNIFORM_Z` (uniform vector-result harness)
- Intrinsics referenced: `svint16_t`, `svuint16_t`, `svasr_s16_m`, `svasr_m`, `svasr_n_s16_m`, `svasr_s16_z`, `svasr_z`, `svasr_n_s16_z`, `svasr_s16_x`, `svasr_x`, `svasr_n_s16_x`
- Types referenced: `svint16_t`, `svuint16_t`, `uint16_t`
- Expected assembly mnemonics: `asr`, `mov`, `movprfx`, `asrr`
- Signal type: compile-only assembly pattern check; there is no runtime execution path in this file.
