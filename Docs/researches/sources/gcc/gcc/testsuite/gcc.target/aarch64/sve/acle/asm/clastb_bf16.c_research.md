# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/clastb_bf16.c

## Purpose
Checks `clastb` selection/fold intrinsics for the lane type in the filename, covering vector-result tieing cases and scalar fold-left forms that seed the operation from an `x`/`w`/`h`/`d` register.

## Important APIs/Data Structures
- Source include surface: `test_sve_acle.h`
- SVE/scalar types exercised: `svbfloat16_t`, `bfloat16_t`
- Test harness macros: `TEST_UNIFORM_Z` (uniform vector-result harness), `TEST_FOLD_LEFT_D` (test harness macro)
- ACLE entry points under test: `svbfloat16_t`, `svclastb_bf16`, `svclastb`, `svclastb_n_bf16`
- Assembly forms expected in comments: `clastb`, `mov`, `movprfx`

## Control Flow
- There is no normal runtime control flow. The file is a flat list of macro-expanded functions, each representing one lowering scenario.
- The scenarios are named to distinguish tieing, untied destinations, predicate mode, operand source, and constant/lane choice: `clastb_bf16_tied1`, `clastb_bf16_tied2`, `clastb_bf16_untied`, `clastb_d0_bf16`, `clastb_d1_bf16`
- When the test runs, GCC compiles the file with `-DCHECK_ASM`, emits assembly for each generated function, and the DejaGnu `check-function-bodies` hook matches that output against the adjacent regex comments.
- The expected sequences also pin down helper instructions around the main opcode: `mov`, `movprfx`.

## Dependencies
- Header include: `test_sve_acle.h`
- DejaGnu directive: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`

## Integration Points
- This file plugs into GCC's AArch64 SVE ACLE assembly testsuite; the generated functions are compile-only probes rather than runtime tests.
- Each macro invocation pairs a type-specific intrinsic with its overloaded alias to verify both front-end name resolution and backend lowering.
- The comment blocks above each generated function act as regex contracts consumed by `check-function-bodies` during the DejaGnu run.
- The BF16 files specifically integrate with feature-gated AArch64 assembler support, so toolchain capability is part of the test boundary.

## Risks
- The scalar fold-left cases are sensitive to how GCC returns the selected element and whether an extra move or `dup` is needed for non-`x0` seeds.
- These files validate only the final assembly pattern, so they are vulnerable to register-allocation noise around tieing and seed placement.

## Test/Build Signals
- Generated checks (5): `clastb_bf16_tied1`, `clastb_bf16_tied2`, `clastb_bf16_untied`, `clastb_d0_bf16`, `clastb_d1_bf16`
- Harness macros used: `TEST_UNIFORM_Z` (uniform vector-result harness), `TEST_FOLD_LEFT_D` (test harness macro)
- Intrinsics referenced: `svbfloat16_t`, `svclastb_bf16`, `svclastb`, `svclastb_n_bf16`
- Types referenced: `svbfloat16_t`, `bfloat16_t`
- Expected assembly mnemonics: `clastb`, `mov`, `movprfx`
- Signal type: compile-only assembly pattern check; there is no runtime execution path in this file.
