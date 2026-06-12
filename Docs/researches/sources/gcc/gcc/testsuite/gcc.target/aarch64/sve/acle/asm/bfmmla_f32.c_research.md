# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/bfmmla_f32.c

## Purpose
Checks BF16 matrix-multiply-accumulate lowering for `svbfmmla_*`, concentrating on accumulator tieing and ensuring GCC emits `bfmmla` directly.

## Important APIs/Data Structures
- Source include surface: `test_sve_acle.h`
- SVE/scalar types exercised: `svfloat32_t`, `svbfloat16_t`
- Test harness macros: `TEST_DUAL_Z` (dual-vector operand harness), `TEST_DUAL_Z_REV` (dual-vector reversed/tied operand harness)
- ACLE entry points under test: `svfloat32_t`, `svbfloat16_t`, `svbfmmla_f32`, `svbfmmla`
- Assembly forms expected in comments: `bfmmla`, `mov`, `movprfx`

## Control Flow
- There is no normal runtime control flow. The file is a flat list of macro-expanded functions, each representing one lowering scenario.
- The scenarios are named to distinguish tieing, untied destinations, predicate mode, operand source, and constant/lane choice: `bfmmla_f32_tied1`, `bfmmla_f32_tied2`, `bfmmla_f32_tied3`, `bfmmla_f32_untied`
- When the test runs, GCC compiles the file with `-DCHECK_ASM`, emits assembly for each generated function, and the DejaGnu `check-function-bodies` hook matches that output against the adjacent regex comments.
- The expected sequences also pin down helper instructions around the main opcode: `mov`, `movprfx`.

## Dependencies
- Header include: `test_sve_acle.h`
- DejaGnu directive: `{ dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } }`
- DejaGnu directive: `{ dg-additional-options "-march=armv8.2-a+sve+bf16" }`
- DejaGnu directive: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`

## Integration Points
- This file plugs into GCC's AArch64 SVE ACLE assembly testsuite; the generated functions are compile-only probes rather than runtime tests.
- Each macro invocation pairs a type-specific intrinsic with its overloaded alias to verify both front-end name resolution and backend lowering.
- The comment blocks above each generated function act as regex contracts consumed by `check-function-bodies` during the DejaGnu run.
- The BF16 files specifically integrate with feature-gated AArch64 assembler support, so toolchain capability is part of the test boundary.

## Risks
- The file is explicitly skipped for `-DSTREAMING_COMPATIBLE`, so streaming-mode interactions are a known boundary.
- Because only assembly shape is checked, alternative expansion strategies or register shuffles would fail the regex even if matrix results stayed correct.

## Test/Build Signals
- Generated checks (4): `bfmmla_f32_tied1`, `bfmmla_f32_tied2`, `bfmmla_f32_tied3`, `bfmmla_f32_untied`
- Harness macros used: `TEST_DUAL_Z` (dual-vector operand harness), `TEST_DUAL_Z_REV` (dual-vector reversed/tied operand harness)
- Intrinsics referenced: `svfloat32_t`, `svbfloat16_t`, `svbfmmla_f32`, `svbfmmla`
- Types referenced: `svfloat32_t`, `svbfloat16_t`
- Expected assembly mnemonics: `bfmmla`, `mov`, `movprfx`
- Signal type: compile-only assembly pattern check; there is no runtime execution path in this file.
