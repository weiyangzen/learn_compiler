# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/pnext_b16.c

## Purpose
This file verifies lowering of `svpnext_b16` for 16-bit predicate granules. It focuses on the `pnext` predicate-iteration instruction and on how GCC handles tied versus untied destination predicates.

## Important APIs/Data Structures
- Harness macros used here: `TEST_UNIFORM_P`.
- ACLE intrinsics exercised: `svpnext_b16`.
- Types visible in the test surface: None beyond the generic SVE test harness..

## Control Flow
Each wrapper is linear. Tied cases issue `pnext` directly on `p0`, while untied cases accept either a copy-then-update sequence or an update in another predicate register followed by a move back to `p0`.

## Dependencies
- `test_sve_acle.h` provides the `TEST_*` macro harness, fixed register naming conventions, and ACLE declaration context.
- The backend must support SVE predicate and vector logical instructions for the lane width encoded by the intrinsic name.

## Integration Points
- It feeds the predicate-construction/test portion of the backend, where condition flags, predicate granularity, and alias encodings must stay consistent with the ACLE surface API.

## Risks
- Untied predicate cases deliberately allow a small set of allocation strategies. If the backend starts using a new but valid sequence outside that set, the regexes will need maintenance.

## Test/Build Signals
- 28 lines in the source file
- 2 macro-generated test cases
- primary harness macros: `TEST_UNIFORM_P`
- includes: `"test_sve_acle.h"`
- observed key mnemonics: `pnext`, `ret`, `mov`
- pass/fail signal is the `check-function-bodies` DejaGnu match against the regex comments rather than runtime execution
