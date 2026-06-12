# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/bic_b.c

## Purpose
Checks predicate-register bit-clear intrinsics, verifying that `svbic*_z` forms lower to the predicate `bic` instruction with the expected operand ordering.

## Important APIs/Data Structures
- Source include surface: `test_sve_acle.h`
- No explicit public type names were found in the macro invocations.
- Test harness macros: `TEST_UNIFORM_P` (predicate-result harness)
- ACLE entry points under test: `svbic_b_z`, `svbic_z`
- Assembly forms expected in comments: `bic`

## Control Flow
- There is no normal runtime control flow. The file is a flat list of macro-expanded functions, each representing one lowering scenario.
- The scenarios are named to distinguish tieing, untied destinations, predicate mode, operand source, and constant/lane choice: `bic_b_z_tied1`, `bic_b_z_tied2`, `bic_b_z_untied`
- When the test runs, GCC compiles the file with `-DCHECK_ASM`, emits assembly for each generated function, and the DejaGnu `check-function-bodies` hook matches that output against the adjacent regex comments.

## Dependencies
- Header include: `test_sve_acle.h`
- DejaGnu directive: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`

## Integration Points
- This file plugs into GCC's AArch64 SVE ACLE assembly testsuite; the generated functions are compile-only probes rather than runtime tests.
- Each macro invocation pairs a type-specific intrinsic with its overloaded alias to verify both front-end name resolution and backend lowering.
- The comment blocks above each generated function act as regex contracts consumed by `check-function-bodies` during the DejaGnu run.
- Predicate-result files exercise P-register allocation and operand ordering rather than Z-register vector dataflow.

## Risks
- Predicate result placement is strict here; operand-order swaps or predicate copy insertion can invalidate the assembly regex.
- The file covers only zeroing predicate forms, so merge-style predicate lowering is outside its scope.

## Test/Build Signals
- Generated checks (3): `bic_b_z_tied1`, `bic_b_z_tied2`, `bic_b_z_untied`
- Harness macros used: `TEST_UNIFORM_P` (predicate-result harness)
- Intrinsics referenced: `svbic_b_z`, `svbic_z`
- Types referenced: 
- Expected assembly mnemonics: `bic`
- Signal type: compile-only assembly pattern check; there is no runtime execution path in this file.
