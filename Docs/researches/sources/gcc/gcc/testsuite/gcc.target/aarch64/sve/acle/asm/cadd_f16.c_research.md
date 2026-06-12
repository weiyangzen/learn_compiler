# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/cadd_f16.c

## Purpose
Checks complex-add intrinsics for the floating-point width in the filename across merge, zeroing, and passthrough predicates, with the architectural rotation immediates `#90` and `#270`.

## Important APIs/Data Structures
- Source include surface: `test_sve_acle.h`
- SVE/scalar types exercised: `svfloat16_t`
- Test harness macros: `TEST_UNIFORM_Z` (uniform vector-result harness)
- ACLE entry points under test: `svfloat16_t`, `svcadd_f16_m`, `svcadd_m`, `svcadd_f16_z`, `svcadd_z`, `svcadd_f16_x`, `svcadd_x`, `svptrue_b16`
- Assembly forms expected in comments: `fcadd`, `mov`, `movprfx`, `ptrue`

## Control Flow
- There is no normal runtime control flow. The file is a flat list of macro-expanded functions, each representing one lowering scenario.
- The scenarios are named to distinguish tieing, untied destinations, predicate mode, operand source, and constant/lane choice: `cadd_90_f16_m_tied1`, `cadd_90_f16_m_tied2`, `cadd_90_f16_m_untied`, `cadd_270_f16_m_tied1`, `cadd_270_f16_m_tied2`, `cadd_270_f16_m_untied`, `cadd_90_f16_z_tied1`, `cadd_90_f16_z_tied2`, `cadd_90_f16_z_untied`, `cadd_270_f16_z_tied1`, `cadd_270_f16_z_tied2`, `cadd_270_f16_z_untied`, `cadd_90_f16_x_tied1`, `cadd_90_f16_x_tied2`, `cadd_90_f16_x_untied`, `cadd_270_f16_x_tied1`, `cadd_270_f16_x_tied2`, `cadd_270_f16_x_untied`, `ptrue_cadd_90_f16_x_tied1`, `ptrue_cadd_90_f16_x_tied2`, `ptrue_cadd_90_f16_x_untied`, `ptrue_cadd_270_f16_x_tied1`, `ptrue_cadd_270_f16_x_tied2`, `ptrue_cadd_270_f16_x_untied`
- When the test runs, GCC compiles the file with `-DCHECK_ASM`, emits assembly for each generated function, and the DejaGnu `check-function-bodies` hook matches that output against the adjacent regex comments.
- The expected sequences also pin down helper instructions around the main opcode: `mov`, `movprfx`, `ptrue`.

## Dependencies
- Header include: `test_sve_acle.h`
- DejaGnu directive: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`

## Integration Points
- This file plugs into GCC's AArch64 SVE ACLE assembly testsuite; the generated functions are compile-only probes rather than runtime tests.
- Each macro invocation pairs a type-specific intrinsic with its overloaded alias to verify both front-end name resolution and backend lowering.
- The comment blocks above each generated function act as regex contracts consumed by `check-function-bodies` during the DejaGnu run.

## Risks
- The allowed rotation immediates are part of the ISA contract, so changes in constant validation or fallback expansion would surface immediately.
- The `svptrue_*` cases make predicate materialization visible, which means backend changes around `ptrue` can break the regex even when `fcadd` selection remains correct.

## Test/Build Signals
- Generated checks (24): `cadd_90_f16_m_tied1`, `cadd_90_f16_m_tied2`, `cadd_90_f16_m_untied`, `cadd_270_f16_m_tied1`, `cadd_270_f16_m_tied2`, `cadd_270_f16_m_untied`, `cadd_90_f16_z_tied1`, `cadd_90_f16_z_tied2`, `cadd_90_f16_z_untied`, `cadd_270_f16_z_tied1`, `cadd_270_f16_z_tied2`, `cadd_270_f16_z_untied`, `cadd_90_f16_x_tied1`, `cadd_90_f16_x_tied2`, `cadd_90_f16_x_untied`, `cadd_270_f16_x_tied1`, `cadd_270_f16_x_tied2`, `cadd_270_f16_x_untied`, `ptrue_cadd_90_f16_x_tied1`, `ptrue_cadd_90_f16_x_tied2`, `ptrue_cadd_90_f16_x_untied`, `ptrue_cadd_270_f16_x_tied1`, `ptrue_cadd_270_f16_x_tied2`, `ptrue_cadd_270_f16_x_untied`
- Harness macros used: `TEST_UNIFORM_Z` (uniform vector-result harness)
- Intrinsics referenced: `svfloat16_t`, `svcadd_f16_m`, `svcadd_m`, `svcadd_f16_z`, `svcadd_z`, `svcadd_f16_x`, `svcadd_x`, `svptrue_b16`
- Types referenced: `svfloat16_t`
- Expected assembly mnemonics: `fcadd`, `mov`, `movprfx`, `ptrue`
- Signal type: compile-only assembly pattern check; there is no runtime execution path in this file.
