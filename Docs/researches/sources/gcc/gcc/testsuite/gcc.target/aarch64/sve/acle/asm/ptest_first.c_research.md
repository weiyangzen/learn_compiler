# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/ptest_first.c

## Purpose
This file verifies predicate test lowering for `svptest_first`. It checks that `ptest` feeds the right condition-code consumer for bool and integer returns, negated forms, and value-selection expressions.

## Important APIs/Data Structures
- Harness macros used here: `TEST_PTEST`.
- ACLE intrinsics exercised: `svptest_first`.
- Types visible in the test surface: `bool`, `int`, `int64_t`.

## Control Flow
These wrappers all start with `ptest`. Bool and integer-return cases immediately convert flags with `cset`, while the final selection tests keep execution linear by using `csel` instead of branches. Negated forms are expressed through the complementary condition code rather than an explicit logical-not instruction.

## Dependencies
- `test_sve_acle.h` provides the `TEST_*` macro harness, fixed register naming conventions, and ACLE declaration context.
- `<stdbool.h>` is included because the file checks both `bool` and integer return forms.
- DejaGnu directives in the source gate compilation and assembly checking: `dg-additional-options "-msve-vector-bits=scalable" `.
- The backend must support SVE predicate and vector logical instructions for the lane width encoded by the intrinsic name.

## Integration Points
- It feeds the predicate-construction/test portion of the backend, where condition flags, predicate granularity, and alias encodings must stay consistent with the ACLE surface API.

## Risks
- The condition-code consumer matters as much as the `ptest` itself. A change from `cset`/`csel` to a different but equivalent flag-using sequence would break the regex-based expectation.

## Test/Build Signals
- 78 lines in the source file
- 8 macro-generated test cases
- primary harness macros: `TEST_PTEST`
- source directives: `dg-additional-options "-msve-vector-bits=scalable" `
- includes: `"test_sve_acle.h"`, `<stdbool.h>`
- observed key mnemonics: `ptest`, `cset`, `ret`, `csel`
- pass/fail signal is the `check-function-bodies` DejaGnu match against the regex comments rather than runtime execution
