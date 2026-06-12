# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/bfmlalb_f32.c

## Purpose
Checks BF16 multiply-accumulate intrinsics for the bottom-half variant, including accumulator tieing and scalar BF16 operand forms.

## Important APIs/Data Structures
- Source include surface: `test_sve_acle.h`
- SVE/scalar types exercised: `svfloat32_t`, `svbfloat16_t`, `bfloat16_t`
- Test harness macros: `TEST_DUAL_Z` (dual-vector operand harness), `TEST_DUAL_Z_REV` (dual-vector reversed/tied operand harness), `TEST_DUAL_ZD` (vector plus scalar element harness)
- ACLE entry points under test: `svfloat32_t`, `svbfloat16_t`, `svbfmlalb_f32`, `svbfmlalb`, `svbfmlalb_n_f32`
- Assembly forms expected in comments: `bfmlalb`, `mov`, `movprfx`

## Control Flow
- There is no normal runtime control flow. The file is a flat list of macro-expanded functions, each representing one lowering scenario.
- The scenarios are named to distinguish tieing, untied destinations, predicate mode, operand source, and constant/lane choice: `bfmlalb_f32_tied1`, `bfmlalb_f32_tied2`, `bfmlalb_f32_tied3`, `bfmlalb_f32_untied`, `bfmlalb_h7_f32_tied1`, `bfmlalb_h7_f32_untied`
- When the test runs, GCC compiles the file with `-DCHECK_ASM`, emits assembly for each generated function, and the DejaGnu `check-function-bodies` hook matches that output against the adjacent regex comments.
- The expected sequences also pin down helper instructions around the main opcode: `mov`, `movprfx`.

## Dependencies
- Header include: `test_sve_acle.h`
- DejaGnu directive: `{ dg-additional-options "-march=armv8.2-a+sve+bf16" }`
- DejaGnu directive: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`

## Integration Points
- This file plugs into GCC's AArch64 SVE ACLE assembly testsuite; the generated functions are compile-only probes rather than runtime tests.
- Each macro invocation pairs a type-specific intrinsic with its overloaded alias to verify both front-end name resolution and backend lowering.
- The comment blocks above each generated function act as regex contracts consumed by `check-function-bodies` during the DejaGnu run.
- The BF16 files specifically integrate with feature-gated AArch64 assembler support, so toolchain capability is part of the test boundary.

## Risks
- The scalar BF16 cases depend on the compiler moving the scalar input into a temporary vector lane in the expected way.
- As with the other BF16 files, assembler feature gating and `movprfx` placement are both part of the observable contract.

## Test/Build Signals
- Generated checks (6): `bfmlalb_f32_tied1`, `bfmlalb_f32_tied2`, `bfmlalb_f32_tied3`, `bfmlalb_f32_untied`, `bfmlalb_h7_f32_tied1`, `bfmlalb_h7_f32_untied`
- Harness macros used: `TEST_DUAL_Z` (dual-vector operand harness), `TEST_DUAL_Z_REV` (dual-vector reversed/tied operand harness), `TEST_DUAL_ZD` (vector plus scalar element harness)
- Intrinsics referenced: `svfloat32_t`, `svbfloat16_t`, `svbfmlalb_f32`, `svbfmlalb`, `svbfmlalb_n_f32`
- Types referenced: `svfloat32_t`, `svbfloat16_t`, `bfloat16_t`
- Expected assembly mnemonics: `bfmlalb`, `mov`, `movprfx`
- Signal type: compile-only assembly pattern check; there is no runtime execution path in this file.
