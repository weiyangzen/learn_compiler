# Research: sources/gcc/gcc/testsuite/jit.dg/test-combination.c

## Purpose
This driver testcase runs many libgccjit unit tests inside one shared context/process iteration to shake out state leakage and composition bugs.

## Important APIs/Data Structures
- Includes `all-non-failing-tests.h`, which provides `testcases[]` and `num_testcases`.
- After undefining `COMBINED_TEST`, it includes `harness.h` to get the normal driver behavior.
- Implements `create_code` and `verify_code` by iterating over the registry and dispatching to each testcase’s hooks.

## Control Flow
- Combined `create_code` loops through `testcases[]`, asking each constituent test to add IR to the same context.
- Combined `verify_code` loops through the same array and runs each verifier on the shared result.
- The harness then repeats the whole combined run across multiple iterations.

## Dependencies
- Depends directly on `all-non-failing-tests.h` and transitively on all included non-failing testcase sources.
- Uses the shared `harness.h` main/test loop.

## Integration Points
- This is the primary integration stress test for cross-test context interference.
- It validates that separately correct test fragments remain correct when cohabiting one context/result.

## Risks
- Failures can be hard to localize because many tests share one compilation unit and one context.
- Any testcase that accidentally mutates global context-wide options can poison later cases, which is why many such tests are excluded in the registry header.

## Test/Build Signals
- Success requires every included testcase’s verifier to pass within the combined run.
- Repeated iteration amplifies detection of hidden state retention bugs.
