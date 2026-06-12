# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/pfirst_b.c

## Purpose
This file verifies lowering of `svpfirst` predicate progression. It checks both in-place and untied forms so the backend must preserve semantics while choosing whether to update the incoming predicate directly or through a temporary.

## Important APIs/Data Structures
- Harness macros used here: `TEST_UNIFORM_P`.
- ACLE intrinsics exercised: `svpfirst_b`, `svpfirst`.
- Types visible in the test surface: None beyond the generic SVE test harness..

## Control Flow
Both wrappers are linear. The tied case updates the destination predicate in place with `pfirst`; the untied case allows either an explicit predicate copy before `pfirst` or a post-update move back to `p0`, so the regex accepts both valid allocation strategies.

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
- observed key mnemonics: `pfirst`, `ret`, `mov`
- pass/fail signal is the `check-function-bodies` DejaGnu match against the regex comments rather than runtime execution
