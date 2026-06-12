# Research: sources/gcc/gcc/testsuite/jit.dg/test-fibonacci.c

## Purpose
Let's try to inject the equivalent of: 0000000001111111111222222222233333333334444444444555555555566666666667 1234567890123456789012345678901234567890123456789012345678901234567890 FIRST_LINE + 0: int FIRST_LINE + 1: my_fibonacci (int x) FIRST_LINE + 2: { FIRST_LINE + 3: if (x < 2) FIRST_LINE + 4: return x; FIRST_LINE + 5: else FIRST_LINE + 6: return my_fibonacci (x - 1) + my_fibonacci (x - 2); FIRST_LINE + 7: } 0000000001111111111222222222233333333334444444444555555555566666666667 1234567890123456789012345678901234567890123456789012345678901234567890 where the source locations are set up to point to the commented-out code above. It should therefore be possible to step through the generated code in the debugger, stepping through the above commented-out code fragement. It is primarily a positive execution test: the file builds IR, compiles it, resolves symbols, and checks runtime behavior.

## Important APIs/Data Structures
- Key libgccjit calls include `gcc_jit_block_end_with_conditional`, `gcc_jit_block_end_with_return`, `gcc_jit_context_get_type`, `gcc_jit_context_new_binary_op`, `gcc_jit_context_new_call`, `gcc_jit_context_new_comparison`, `gcc_jit_context_new_function`, `gcc_jit_context_new_location`, `gcc_jit_context_new_param`, `gcc_jit_context_new_rvalue_from_int`, `gcc_jit_function_new_block`, `gcc_jit_param_as_rvalue`, `gcc_jit_result_get_code`.
- The test also depends on enum/macro selections such as `GCC_JIT_BINARY_OP_MINUS`, `GCC_JIT_BINARY_OP_PLUS`, `GCC_JIT_COMPARISON_LT`, `GCC_JIT_FUNCTION_EXPORTED`, `GCC_JIT_TYPE_INT`.
- Important data structures in the file are basic blocks, params that model the source snippet being encoded.

## Control Flow
- `create_code` constructs the JIT IR for the scenario under test.
- `verify_code` resolves generated entry points from the compiled result and executes runtime checks through the harness.
- The IR is staged across multiple basic blocks (3 block creations appear in the source), so control flow shape is part of the behavior being tested.
- A conditional branch is used to encode source-level branching or recursion base cases.
- Call construction is central to the scenario, so the test exercises libgccjit argument validation in addition to basic IR building.

## Dependencies
- Depends on `libgccjit.h` for all public JIT object types and builder APIs.
- Depends on `harness.h` for the test entry contract plus `CHECK_*`, `note`, and compile/run orchestration.

## Integration Points
- Exports named entry points that the harness looks up with `gcc_jit_result_get_code`, so symbol naming is part of the contract.

## Risks
- The test is sensitive to frontend and optimizer behavior because it checks concrete runtime values, symbol visibility, or printed debug strings.
- Location and debug-info expectations can fail if optimization, file naming, or debugger integration changes.

## Test/Build Signals
- Harness assertions are the primary pass/fail signal after IR creation.
- Successful tests usually validate by materializing function pointers from the result and executing them.
