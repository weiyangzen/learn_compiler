# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/andv_u16.c

## Purpose
Checks an SVE horizontal bitwise-AND reduction for the lane type encoded in the filename, verifying that the ACLE reduction intrinsic lowers to a single `andv` followed by scalar extraction.

## Important APIs/Data Structures
- Source include surface: `test_sve_acle.h`
- SVE/scalar types exercised: `uint16_t`, `svuint16_t`
- Test harness macros: `TEST_REDUCTION_X` (scalar reduction harness)
- ACLE entry points under test: `svuint16_t`, `svandv_u16`, `svandv`
- Assembly forms expected in comments: `andv`, `umov`

## Control Flow
- There is no normal runtime control flow. The file is a flat list of macro-expanded functions, each representing one lowering scenario.
- The scenarios are named to distinguish tieing, untied destinations, predicate mode, operand source, and constant/lane choice: `andv_x0_u16`
- When the test runs, GCC compiles the file with `-DCHECK_ASM`, emits assembly for each generated function, and the DejaGnu `check-function-bodies` hook matches that output against the adjacent regex comments.
- The expected sequences also pin down helper instructions around the main opcode: `umov`.

## Dependencies
- Header include: `test_sve_acle.h`
- DejaGnu directive: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`

## Integration Points
- This file plugs into GCC's AArch64 SVE ACLE assembly testsuite; the generated functions are compile-only probes rather than runtime tests.
- Each macro invocation pairs a type-specific intrinsic with its overloaded alias to verify both front-end name resolution and backend lowering.
- The comment blocks above each generated function act as regex contracts consumed by `check-function-bodies` during the DejaGnu run.

## Risks
- The test is sensitive to how GCC materializes the reduced scalar (`umov`/return register handling) even when the reduction value itself is unchanged.
- Because this is an assembly-shape test, harmless backend scheduling or register-choice changes can still break the regex match.

## Test/Build Signals
- Generated checks (1): `andv_x0_u16`
- Harness macros used: `TEST_REDUCTION_X` (scalar reduction harness)
- Intrinsics referenced: `svuint16_t`, `svandv_u16`, `svandv`
- Types referenced: `uint16_t`, `svuint16_t`
- Expected assembly mnemonics: `andv`, `umov`
- Signal type: compile-only assembly pattern check; there is no runtime execution path in this file.
