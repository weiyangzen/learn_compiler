# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/asrd_s32.c

## Purpose
Checks rounding arithmetic-right-shift intrinsics (`asrd`) for the signed lane width in the filename across `_m`, `_z`, and `_x` predication with immediate counts.

## Important APIs/Data Structures
- Source include surface: `test_sve_acle.h`
- SVE/scalar types exercised: `svint32_t`
- Test harness macros: `TEST_UNIFORM_Z` (uniform vector-result harness)
- ACLE entry points under test: `svint32_t`, `svasrd_n_s32_m`, `svasrd_m`, `svasrd_n_s32_z`, `svasrd_z`, `svasrd_n_s32_x`, `svasrd_x`
- Assembly forms expected in comments: `asrd`, `movprfx`

## Control Flow
- There is no normal runtime control flow. The file is a flat list of macro-expanded functions, each representing one lowering scenario.
- The scenarios are named to distinguish tieing, untied destinations, predicate mode, operand source, and constant/lane choice: `asrd_1_s32_m_tied1`, `asrd_1_s32_m_untied`, `asrd_2_s32_m_tied1`, `asrd_2_s32_m_untied`, `asrd_32_s32_m_tied1`, `asrd_32_s32_m_untied`, `asrd_1_s32_z_tied1`, `asrd_1_s32_z_untied`, `asrd_2_s32_z_tied1`, `asrd_2_s32_z_untied`, `asrd_32_s32_z_tied1`, `asrd_32_s32_z_untied`, `asrd_1_s32_x_tied1`, `asrd_1_s32_x_untied`, `asrd_2_s32_x_tied1`, `asrd_2_s32_x_untied`, `asrd_32_s32_x_tied1`, `asrd_32_s32_x_untied`
- When the test runs, GCC compiles the file with `-DCHECK_ASM`, emits assembly for each generated function, and the DejaGnu `check-function-bodies` hook matches that output against the adjacent regex comments.
- The expected sequences also pin down helper instructions around the main opcode: `movprfx`.

## Dependencies
- Header include: `test_sve_acle.h`
- DejaGnu directive: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`

## Integration Points
- This file plugs into GCC's AArch64 SVE ACLE assembly testsuite; the generated functions are compile-only probes rather than runtime tests.
- Each macro invocation pairs a type-specific intrinsic with its overloaded alias to verify both front-end name resolution and backend lowering.
- The comment blocks above each generated function act as regex contracts consumed by `check-function-bodies` during the DejaGnu run.

## Risks
- Only immediate forms are covered here, so regressions in variable-count lowering would not be caught by this file.
- The test assumes exact `asrd` encodings for boundary shift counts; alternative but equivalent expansion strategies would fail the regex.

## Test/Build Signals
- Generated checks (18): `asrd_1_s32_m_tied1`, `asrd_1_s32_m_untied`, `asrd_2_s32_m_tied1`, `asrd_2_s32_m_untied`, `asrd_32_s32_m_tied1`, `asrd_32_s32_m_untied`, `asrd_1_s32_z_tied1`, `asrd_1_s32_z_untied`, `asrd_2_s32_z_tied1`, `asrd_2_s32_z_untied`, `asrd_32_s32_z_tied1`, `asrd_32_s32_z_untied`, `asrd_1_s32_x_tied1`, `asrd_1_s32_x_untied`, `asrd_2_s32_x_tied1`, `asrd_2_s32_x_untied`, `asrd_32_s32_x_tied1`, `asrd_32_s32_x_untied`
- Harness macros used: `TEST_UNIFORM_Z` (uniform vector-result harness)
- Intrinsics referenced: `svint32_t`, `svasrd_n_s32_m`, `svasrd_m`, `svasrd_n_s32_z`, `svasrd_z`, `svasrd_n_s32_x`, `svasrd_x`
- Types referenced: `svint32_t`
- Expected assembly mnemonics: `asrd`, `movprfx`
- Signal type: compile-only assembly pattern check; there is no runtime execution path in this file.
