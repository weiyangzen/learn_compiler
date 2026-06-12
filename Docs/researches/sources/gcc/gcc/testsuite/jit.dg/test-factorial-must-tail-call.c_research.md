# Research: sources/gcc/gcc/testsuite/jit.dg/test-factorial-must-tail-call.c

## Purpose
Let's try to inject the equivalent of: int my_factorial_must_tail_call (int x) { if (x < 2) return x; else return x * my_factorial_must_tail_call (x - 1); } and mark the call as requiring tail-call-optimization. It is primarily a positive execution test: the file builds IR, compiles it, resolves symbols, and checks runtime behavior.

## Important APIs/Data Structures
- Key libgccjit calls include `gcc_jit_block_end_with_conditional`, `gcc_jit_block_end_with_return`, `gcc_jit_context_get_type`, `gcc_jit_context_new_binary_op`, `gcc_jit_context_new_call`, `gcc_jit_context_new_comparison`, `gcc_jit_context_new_function`, `gcc_jit_context_new_param`, `gcc_jit_context_new_rvalue_from_int`, `gcc_jit_function_new_block`, `gcc_jit_param_as_rvalue`, `gcc_jit_result_get_code`, `gcc_jit_rvalue_set_bool_require_tail_call`.
- The test also depends on enum/macro selections such as `GCC_JIT_BINARY_OP_MINUS`, `GCC_JIT_BINARY_OP_MULT`, `GCC_JIT_COMPARISON_LT`, `GCC_JIT_FUNCTION_EXPORTED`, `GCC_JIT_TYPE_INT`.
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
- Tail-call requirements are backend-sensitive and can fail for ABI or code-generation reasons beyond the source-level intent.

## Test/Build Signals
- Harness assertions are the primary pass/fail signal after IR creation.
- Successful tests usually validate by materializing function pointers from the result and executing them.
