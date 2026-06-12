# Research: sources/gcc/gcc/testsuite/jit.dg/test-builtin-unreachable.c

## Purpose
This testcase verifies that libgccjit can compile code containing `__builtin_unreachable` without crashing or misbuilding the IR, covering a specific regression (PR jit/95426).

## Important APIs/Data Structures
- Forces optimization level 0 inside `create_code`.
- Retrieves builtin `__builtin_unreachable` with `gcc_jit_context_get_builtin_function`.
- Generates exported function `test_pr95426_unreachable(int i)` that evaluates the builtin and then contains a return.

## Control Flow
- `create_code` builds one block that calls `__builtin_unreachable` and then ends with a return of the parameter.
- `verify_code` checks only that the generated symbol exists; it intentionally does not execute the function.

## Dependencies
- Depends on builtin lookup support and `harness.h`.
- Tied to the specific historical bug referenced in the comment.

## Integration Points
- Exercises an unusual control-flow edge case between frontend IR construction and GCC’s unreachable semantics.
- Ensures embedders can express unreachable points without crashing compilation.

## Risks
- Running the code would be undefined, so the test can only verify successful compilation and symbol materialization.
- Control-flow validation around unreachable nodes is an area where optimizer assumptions can regress.

## Test/Build Signals
- Success means compilation succeeds and the symbol can be retrieved from the JIT result.
- The non-execution policy is itself part of the test design.
