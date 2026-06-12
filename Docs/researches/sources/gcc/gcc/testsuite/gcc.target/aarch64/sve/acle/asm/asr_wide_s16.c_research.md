# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/asr_wide_s16.c

## Purpose
Checks wide arithmetic-right-shift intrinsics where the shifted data vector and the shift-count source have different element widths, covering merge, zeroing, and passthrough forms plus scalar and immediate shift counts.

## Important APIs/Data Structures
- Source include surface: `test_sve_acle.h`
- SVE/scalar types exercised: `svint16_t`, `svuint64_t`, `uint64_t`
- Test harness macros: `TEST_DUAL_Z` (dual-vector operand harness), `TEST_DUAL_Z_REV` (dual-vector reversed/tied operand harness), `TEST_UNIFORM_ZX` (vector result with scalar/register operand harness), `TEST_UNIFORM_Z` (uniform vector-result harness)
- ACLE entry points under test: `svint16_t`, `svuint64_t`, `svasr_wide_s16_m`, `svasr_wide_m`, `svasr_wide_n_s16_m`, `svasr_wide_s16_z`, `svasr_wide_z`, `svasr_wide_n_s16_z`, `svasr_wide_s16_x`, `svasr_wide_x`, `svasr_wide_n_s16_x`
- Assembly forms expected in comments: `asr`, `mov`, `movprfx`

## Control Flow
- There is no normal runtime control flow. The file is a flat list of macro-expanded functions, each representing one lowering scenario.
- The scenarios are named to distinguish tieing, untied destinations, predicate mode, operand source, and constant/lane choice: `asr_wide_s16_m_tied1`, `asr_wide_s16_m_tied2`, `asr_wide_s16_m_untied`, `asr_wide_x0_s16_m_tied1`, `asr_wide_x0_s16_m_untied`, `asr_wide_1_s16_m_tied1`, `asr_wide_1_s16_m_untied`, `asr_wide_15_s16_m_tied1`, `asr_wide_15_s16_m_untied`, `asr_wide_16_s16_m_tied1`, `asr_wide_16_s16_m_untied`, `asr_wide_s16_z_tied1`, `asr_wide_s16_z_tied2`, `asr_wide_s16_z_untied`, `asr_wide_x0_s16_z_tied1`, `asr_wide_x0_s16_z_untied`, `asr_wide_1_s16_z_tied1`, `asr_wide_1_s16_z_untied`, `asr_wide_15_s16_z_tied1`, `asr_wide_15_s16_z_untied`, `asr_wide_16_s16_z_tied1`, `asr_wide_16_s16_z_untied`, `asr_wide_s16_x_tied1`, `asr_wide_s16_x_tied2`, `asr_wide_s16_x_untied`, `asr_wide_x0_s16_x_tied1`, `asr_wide_x0_s16_x_untied`, `asr_wide_1_s16_x_tied1`, `asr_wide_1_s16_x_untied`, `asr_wide_15_s16_x_tied1`, `asr_wide_15_s16_x_untied`, `asr_wide_16_s16_x_tied1`, `asr_wide_16_s16_x_untied`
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
- These cases depend on GCC preserving the wide shift operand width and, in some variants, using the reversed-operand encoding the comments allow.
- Immediate-range handling and `movprfx` placement are both regex-sensitive and can regress independently of functional correctness.

## Test/Build Signals
- Generated checks (33): `asr_wide_s16_m_tied1`, `asr_wide_s16_m_tied2`, `asr_wide_s16_m_untied`, `asr_wide_x0_s16_m_tied1`, `asr_wide_x0_s16_m_untied`, `asr_wide_1_s16_m_tied1`, `asr_wide_1_s16_m_untied`, `asr_wide_15_s16_m_tied1`, `asr_wide_15_s16_m_untied`, `asr_wide_16_s16_m_tied1`, `asr_wide_16_s16_m_untied`, `asr_wide_s16_z_tied1`, `asr_wide_s16_z_tied2`, `asr_wide_s16_z_untied`, `asr_wide_x0_s16_z_tied1`, `asr_wide_x0_s16_z_untied`, `asr_wide_1_s16_z_tied1`, `asr_wide_1_s16_z_untied`, `asr_wide_15_s16_z_tied1`, `asr_wide_15_s16_z_untied`, `asr_wide_16_s16_z_tied1`, `asr_wide_16_s16_z_untied`, `asr_wide_s16_x_tied1`, `asr_wide_s16_x_tied2`, `asr_wide_s16_x_untied`, `asr_wide_x0_s16_x_tied1`, `asr_wide_x0_s16_x_untied`, `asr_wide_1_s16_x_tied1`, `asr_wide_1_s16_x_untied`, `asr_wide_15_s16_x_tied1`, `asr_wide_15_s16_x_untied`, `asr_wide_16_s16_x_tied1`, `asr_wide_16_s16_x_untied`
- Harness macros used: `TEST_DUAL_Z` (dual-vector operand harness), `TEST_DUAL_Z_REV` (dual-vector reversed/tied operand harness), `TEST_UNIFORM_ZX` (vector result with scalar/register operand harness), `TEST_UNIFORM_Z` (uniform vector-result harness)
- Intrinsics referenced: `svint16_t`, `svuint64_t`, `svasr_wide_s16_m`, `svasr_wide_m`, `svasr_wide_n_s16_m`, `svasr_wide_s16_z`, `svasr_wide_z`, `svasr_wide_n_s16_z`, `svasr_wide_s16_x`, `svasr_wide_x`, `svasr_wide_n_s16_x`
- Types referenced: `svint16_t`, `svuint64_t`, `uint64_t`
- Expected assembly mnemonics: `asr`, `mov`, `movprfx`
- Signal type: compile-only assembly pattern check; there is no runtime execution path in this file.
