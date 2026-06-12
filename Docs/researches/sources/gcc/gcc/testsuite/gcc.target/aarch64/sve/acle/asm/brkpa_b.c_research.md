# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/brkpa_b.c

## Purpose
Checks SVE predicate break instructions, validating the exact predicate result form (`_m` or `_z`) and the operand tieing patterns encoded in the test names.

## Important APIs/Data Structures
- Source include surface: `test_sve_acle.h`
- No explicit public type names were found in the macro invocations.
- Test harness macros: `TEST_UNIFORM_P` (predicate-result harness)
- ACLE entry points under test: `svbrkpa_b_z`, `svbrkpa_z`
- Assembly forms expected in comments: `brkpa`

## Control Flow
- There is no normal runtime control flow. The file is a flat list of macro-expanded functions, each representing one lowering scenario.
- The scenarios are named to distinguish tieing, untied destinations, predicate mode, operand source, and constant/lane choice: `brkpa_b_z_tied1`, `brkpa_b_z_tied2`, `brkpa_b_z_untied`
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
- Predicate register allocation is especially fragile in these files; some cases intentionally allow multiple sequences or avoid a strict check because the source notes a bad RA choice.
- These tests only cover assembly shape, so semantic regressions that preserve the same instruction mnemonic but alter surrounding predicate state would need other coverage.

## Test/Build Signals
- Generated checks (3): `brkpa_b_z_tied1`, `brkpa_b_z_tied2`, `brkpa_b_z_untied`
- Harness macros used: `TEST_UNIFORM_P` (predicate-result harness)
- Intrinsics referenced: `svbrkpa_b_z`, `svbrkpa_z`
- Types referenced: 
- Expected assembly mnemonics: `brkpa`
- Signal type: compile-only assembly pattern check; there is no runtime execution path in this file.
